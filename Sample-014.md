```java

package wiki.snippets;

import java.awt.EventQueue;

import javax.swing.JFrame;
import javax.swing.JScrollPane;
import javax.swing.JSplitPane;

import org.beanfabrics.ModelProvider;
import org.beanfabrics.Path;
import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.ListPM;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.support.OnChange;
import org.beanfabrics.support.PropertySupport;
import org.beanfabrics.swing.table.BnColumn;
import org.beanfabrics.swing.table.BnTable;
/**
 * This sample demonstrates related master/detail tables.
 *  
 * The selected row in the left (master) table defines the rows
 * in the right (detail) table.
 */
public class Sample014 {
    static class ProductPM extends AbstractPM {
        TextPM name = new TextPM();
        public ProductPM() {
            PMManager.setup(this);
            name.setEditable(false);
        }
    }
    static class CategoryPM extends AbstractPM {
        TextPM title = new TextPM();
        ListPM<ProductPM> products = new ListPM<ProductPM>();
        
        public CategoryPM() {
            PMManager.setup(this);
            title.setEditable(false);
        }
    }
    static class CategoryListPM extends ListPM<CategoryPM> {
        CategoryPM selected;
        
        public CategoryListPM() {
            PMManager.setup(this);
        }
        
        @OnChange(path="this")
        void updateSelected() {
            // find out which element is the topmost selected element
            CategoryPM firstSelected = getSelection().getFirst();
            if ( equals( firstSelected, selected)) {
                return;
            } else {
                // assign it to the "selected" property
                selected = firstSelected;
                // inform listeners
                PropertySupport.get(this).refresh();
            }
        }
    }
    
    public static void main(String[] args) {
        final CategoryListPM model = new CategoryListPM();
        populate( model);
        
        EventQueue.invokeLater( new Runnable() {
        
            public void run() {
                ModelProvider modelProvider = new ModelProvider();
                modelProvider.setPresentationModel( model);
                
                BnTable masterTable = new BnTable();
                masterTable.setModelProvider(modelProvider);
                masterTable.setPath( new Path("this"));
                masterTable.setColumns( new BnColumn[] {
                        new BnColumn(new Path("title"), "CategoryPM")
                });
                
                BnTable detailTable = new BnTable();
                detailTable.setModelProvider(modelProvider);
                detailTable.setPath(new Path("this.selected.products"));
                detailTable.setColumns( new BnColumn[] {
                        new BnColumn( new Path("name"), "ProductPM")
                });
                
                JFrame frame = new JFrame("Master/Detail Tables");
                JSplitPane splitPane = new JSplitPane();
                splitPane.setLeftComponent( new JScrollPane(masterTable));
                splitPane.setRightComponent(new JScrollPane(detailTable));
                splitPane.setDividerLocation(100);
                frame.add(splitPane);
                
                frame.setSize(400,300);
                frame.setLocationRelativeTo(null);
                frame.setVisible(true);
            }
        });
    }
    
    static void populate(CategoryListPM list) {
        for( int c=0; c<5; c++) {
            CategoryPM cat = new CategoryPM();
            cat.title.setText("CategoryPM "+c);
            for( int p=0; p<10; p++) {
                ProductPM prod = new ProductPM();
                prod.name.setText("ProductPM "+c+","+p);
                cat.products.add(prod);
            }
            list.add(cat);
        }
    }
}


```
