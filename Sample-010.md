```java
package wiki.snippets;

import java.awt.BorderLayout;
import java.awt.EventQueue;
import java.awt.FlowLayout;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;
import java.text.DecimalFormat;
import java.text.NumberFormat;

import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JPanel;
import javax.swing.JScrollPane;
import javax.swing.JSplitPane;

import org.beanfabrics.ModelProvider;
import org.beanfabrics.View;
import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.DecimalPM;
import org.beanfabrics.model.IntegerPM;
import org.beanfabrics.model.ListPM;
import org.beanfabrics.model.MapPM;
import org.beanfabrics.model.OperationPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.support.OnChange;
import org.beanfabrics.support.Operation;
import org.beanfabrics.support.Validation;
import org.beanfabrics.swing.BnButton;
import org.beanfabrics.swing.BnLabel;
import org.beanfabrics.swing.table.BnColumnBuilder;
import org.beanfabrics.swing.table.BnTable;

/**
 * Shopping Cart Example with Data Layer, UI Model Layer and View Layer.
 */
public class Sample010 {

    //  Data Layer #

    static class Product {
        String name;
        double price;

        public Product(String name, double price) {
            this.name = name;
            this.price = price;
        }

        @Override
        public int hashCode() {
            final int prime = 31;
            int result = 1;
            result = prime * result + ((name == null) ? 0 : name.hashCode());
            return result;
        }

        @Override
        public boolean equals(Object obj) {
            if (this == obj)
                return true;
            if (obj == null)
                return false;
            if (getClass() != obj.getClass())
                return false;
            Product other = (Product)obj;
            if (name == null) {
                if (other.name != null)
                    return false;
            } else if (!name.equals(other.name))
                return false;
            return true;
        }
    }

    static Product[] listOfProducts = new Product[] { new Product("Mac Book", 949.0), new Product("Mac Book Air", 1699.0), new Product("Mac Book Pro", 1799.0), new Product("Mac Mini", 499.0), new Product("iMac", 999.0),
            new Product("Mac Pro", 2499.0) };

    static class OrderItem {
        Product product;
        int number;

        public OrderItem(int number, Product product) {
            this.number = number;
            this.product = product;
        }
    }

    static class Order {
        OrderItem[] items;

        public Order(OrderItem[] items) {
            this.items = items;
        }

        public double getTotal() {
            double result = 0.0;
            for (OrderItem item : items) {
                result += item.number * item.product.price;
            }
            return result;
        }
    }

    interface ShoppingSession {
        void submitOrder(Order order);
    }

    // # UI Model Layer #

    static class AmountOfMoneyPM extends DecimalPM {
        public AmountOfMoneyPM() {
            setFormat(new Format((DecimalFormat)NumberFormat.getCurrencyInstance()));
        }
    }

    static class ProductPM extends AbstractPM {
        TextPM name = new TextPM();
        AmountOfMoneyPM price = new AmountOfMoneyPM();
        Product product;

        public ProductPM() {
            PMManager.setup(this);
            name.setEditable(false);
            price.setEditable(false);
        }

        public ProductPM(Product product) {
            this();
            this.setProduct(product);
        }

        void setProduct(Product prod) {
            this.product = prod;
            name.setText(prod.name);
            price.setDouble(prod.price);
        }

        Product getProduct() {
            return product;
        }
    }

    static class ProductListPM extends ListPM<ProductPM> {
        public ProductListPM() {
        }

        public void setProducts(Product[] prods) {
            for (Product p : prods) {
                add(new ProductPM(p));
            }
        }
    }

    static class OrderItemPM extends AbstractPM {
        ProductPM product = new ProductPM();
        IntegerPM number = new IntegerPM();
        AmountOfMoneyPM price = new AmountOfMoneyPM();

        public OrderItemPM() {
            PMManager.setup(this);
            price.setEditable(false);
        }

        public void setProduct(Product prod) {
            product.setProduct(prod);
            number.setInteger(0);
        }

        public void addNumber(int number) {
            this.number.setInteger(this.number.getInteger() + number);
        }

        @OnChange(path = "number")
        void updatePrice() {
            if (number.isValid() && !number.isEmpty()) {
                price.setDouble(product.price.getDouble() * number.getInteger());
            } else {
                price.setText(null);
            }
        }

        OrderItem getOrderItem() {
            return new OrderItem(number.getInteger(), product.getProduct());
        }

    }

    static class ShoppingCartPM extends AbstractPM {
        ProductListPM products = new ProductListPM();
        MapPM<Product, OrderItemPM> items = new MapPM<Product, OrderItemPM>();
        AmountOfMoneyPM totalPrice = new AmountOfMoneyPM();
        OperationPM addSelectedProducts = new OperationPM();
        OperationPM removeSelectedItems = new OperationPM();
        OperationPM submit = new OperationPM();
        ShoppingSession session;

        public ShoppingCartPM(ShoppingSession session) {
            PMManager.setup(this);
            products.setProducts(listOfProducts);
            setSession(session);
            updateTotalPrice();
        }

        private void setSession(ShoppingSession session) {
            this.session = session;
            revalidateProperties();
        }

        @OnChange(path = "items")
        void updateTotalPrice() {
            double sum = 0.0;
            for (OrderItemPM i : items) {
                if (i.price.isValid() && !i.price.isEmpty())
                    sum += i.price.getDouble();
            }
            totalPrice.setDouble(sum);
        }

        @Operation
        void addSelectedProducts() {
            for (ProductPM pm : products.getSelection()) {
                Product prod = pm.getProduct();
                OrderItemPM opm = items.get(prod);
                if (opm == null) {
                    opm = new OrderItemPM();
                    opm.setProduct(prod);
                    items.put(prod, opm);
                }
                opm.addNumber(1);
            }
        }

        @Validation(path = "addSelectedProducts")
        boolean canAddSelectedProducts() {
            return products.getSelection().isEmpty() == false;
        }

        @Operation
        void removeSelectedItems() {
            items.removeAll(items.getSelection());
        }

        @Validation(path = "removeSelectedItems")
        boolean canRemoveSelectedItems() {
            return !items.getSelection().isEmpty();
        }

        @Operation
        void submit() {
            session.submitOrder(getOrder());
            items.clear();
            products.getSelection().clear();
        }

        @Validation(path = "submit")
        boolean canSubmit() {
            return session != null && isValid();
        }

        Order getOrder() {
            OrderItem[] orderItems = new OrderItem[items.size()];
            int i = 0;
            for (OrderItemPM opm : items) {
                orderItems[i++] = opm.getOrderItem();
            }
            return new Order(orderItems);
        }

    }

    // # View Layer #

    public static class ShoppingCartPanel extends JPanel implements View<ShoppingCartPM> {
        private BnButton submitButton;
        private BnButton removeButton;
        private BnLabel totalPriceLabel;
        private JPanel footerPanel;
        private BnButton addButton;
        private JPanel headerPanel;
        private BnTable orderitemsTable;
        private BnTable productTable;
        private JScrollPane scrollPane_1;
        private JScrollPane scrollPane;
        private JSplitPane splitPane;
        private ModelProvider localProvider = new ModelProvider(); // @wb:location=8,429

        public ShoppingCartPM getPresentationModel() {
            return localProvider.getPresentationModel();
        }

        public void setPresentationModel(ShoppingCartPM pModel) {
            localProvider.setPresentationModel(pModel);
        }

        public ShoppingCartPanel() {
            super();
            localProvider.setPresentationModelType(ShoppingCartPM.class);
            setLayout(new BorderLayout());
            add(getSplitPane(), BorderLayout.CENTER);
            add(getHeaderPanel(), BorderLayout.NORTH);
            add(getFooterPanel(), BorderLayout.SOUTH);
            
        }

        /**
         * @return
         */
        protected JSplitPane getSplitPane() {
            if (splitPane == null) {
                splitPane = new JSplitPane();
                splitPane.setDividerLocation(200);
                splitPane.setLeftComponent(getScrollPane());
                splitPane.setRightComponent(getScrollPane_1());
            }
            return splitPane;
        }

        /**
         * @return
         */
        protected JScrollPane getScrollPane() {
            if (scrollPane == null) {
                scrollPane = new JScrollPane();
                scrollPane.setViewportView(getProductTable());
            }
            return scrollPane;
        }

        /**
         * @return
         */
        protected JScrollPane getScrollPane_1() {
            if (scrollPane_1 == null) {
                scrollPane_1 = new JScrollPane();
                scrollPane_1.setViewportView(getOrderitemsTable());
            }
            return scrollPane_1;
        }

        /**
         * @return
         */
        protected BnTable getProductTable() {
            if (productTable == null) {
                productTable = new BnTable();
                productTable.setPath(new org.beanfabrics.Path("this.products"));
                productTable.setModelProvider(localProvider);
                productTable.setColumns(new BnColumnBuilder().addColumn().withPath("name").withName("Product").addColumn().withPath("price").withName("Price").withWidth(80).withWidthFixed(true).withAlignment(BnColumnBuilder.ALIGNMENT_RIGHT).build());
                productTable.addMouseListener(new MouseAdapter() {
                    @Override
                    public void mouseClicked(MouseEvent e) {
                        if (e.getButton() == MouseEvent.BUTTON1 && e.getClickCount() == 2) {
                            getAddButton().doClick();
                        }
                    }
                });
            }
            return productTable;
        }

        /**
         * @return
         */
        protected BnTable getOrderitemsTable() {
            if (orderitemsTable == null) {
                orderitemsTable = new BnTable();
                orderitemsTable.setPath(new org.beanfabrics.Path("this.items"));
                orderitemsTable.setModelProvider(localProvider);
                orderitemsTable.setColumns(new BnColumnBuilder().addColumn().withPath("product.name").withName("Product").addColumn().withPath("product.price").withName("Product Price").withWidth(80).withWidthFixed(true)
                        .withAlignment(BnColumnBuilder.ALIGNMENT_RIGHT).addColumn().withPath("number").withName("# Items").withWidth(60).withWidthFixed(true).withAlignment(BnColumnBuilder.ALIGNMENT_RIGHT).addColumn().withPath("price")
                        .withName("Price").withWidth(80).withWidthFixed(true).withAlignment(BnColumnBuilder.ALIGNMENT_RIGHT).build());
            }
            return orderitemsTable;
        }

        /**
         * @return
         */
        protected JPanel getHeaderPanel() {
            if (headerPanel == null) {
                headerPanel = new JPanel();
            }
            return headerPanel;
        }

        /**
         * @return
         */
        protected BnButton getAddButton() {
            if (addButton == null) {
                addButton = new BnButton();
                addButton.setPath(new org.beanfabrics.Path("this.addSelectedProducts"));
                addButton.setModelProvider(localProvider);
                addButton.setText("Add to Cart");
            }
            return addButton;
        }

        /**
         * @return
         */
        protected JPanel getFooterPanel() {
            if (footerPanel == null) {
                footerPanel = new JPanel();
                footerPanel.setLayout( new FlowLayout(FlowLayout.LEFT));
                footerPanel.add(getAddButton());
                footerPanel.add(getRemoveButton());                
                footerPanel.add(getSubmitButton());
                footerPanel.add(new JLabel("Price total:"));
                footerPanel.add(getTotalPriceLabel());
            }
            return footerPanel;
        }

        /**
         * @return
         */
        protected BnLabel getTotalPriceLabel() {
            if (totalPriceLabel == null) {
                totalPriceLabel = new BnLabel();
                totalPriceLabel.setPath(new org.beanfabrics.Path("this.totalPrice"));
                totalPriceLabel.setModelProvider(localProvider);
            }
            return totalPriceLabel;
        }

        /**
         * @return
         */
        protected BnButton getRemoveButton() {
            if (removeButton == null) {
                removeButton = new BnButton();
                removeButton.setPath(new org.beanfabrics.Path("this.removeSelectedItems"));
                removeButton.setModelProvider(localProvider);
                removeButton.setText("Remove from Cart");
            }
            return removeButton;
        }

        /**
         * @return
         */
        protected BnButton getSubmitButton() {
            if (submitButton == null) {
                submitButton = new BnButton();
                submitButton.setPath(new org.beanfabrics.Path("this.submit"));
                submitButton.setModelProvider(localProvider);
                submitButton.setText("Submit Order");
            }
            return submitButton;
        }

    }

    // # DirectoryViewer Program #

    public static void main(String[] args) {

        EventQueue.invokeLater(new Runnable() {

            public void run() {
                final JFrame frame = new JFrame("Shopping Cart");

                ShoppingSession session = new ShoppingSession() {
                    public void submitOrder(Order order) {
                        DecimalFormat moneyFormat = new DecimalFormat("#.## \u20AC");
                        JOptionPane.showMessageDialog(frame, "Your order with the value of " + moneyFormat.format(order.getTotal()) + " has been submitted");
                    }
                };
                ShoppingCartPM cart = new ShoppingCartPM(session);

                ShoppingCartPanel panel = new ShoppingCartPanel();
                panel.setPresentationModel(cart);

                frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
                frame.getContentPane().add(panel);
                frame.setSize(700, 400);
                frame.setLocationRelativeTo(null);
                frame.setVisible(true);
            }
        });
    }
}

```
