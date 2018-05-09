```java

package wiki.snippets;

import java.awt.BorderLayout;
import java.awt.EventQueue;

import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.swing.JScrollPane;

import org.beanfabrics.ModelProvider;
import org.beanfabrics.Path;
import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.ListPM;
import org.beanfabrics.model.OperationPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.support.Operation;
import org.beanfabrics.support.Validation;
import org.beanfabrics.swing.BnButton;
import org.beanfabrics.swing.table.BnColumn;
import org.beanfabrics.swing.table.BnTable;

/**
 * This snippet demonstrates how to move selected elements inside a list
 * by using {@link ListPM#swap(int, int)}.
 */
public class Sample016 {
    
    /**
     * Main program
     */
    public static void main(String[] args) {
        
        EventQueue.invokeLater( new Runnable() {
        
            public void run() {
                MyFrame dlg = new MyFrame();
                
                dlg.setSize(400, 400);
                dlg.setLocationRelativeTo(null);
                dlg.setVisible(true);
        
            }
        });
    }
    
    
    /**
     * Model for a row
     */
    public static class MyRowPM extends AbstractPM {
        TextPM name = new TextPM();
        
        public MyRowPM(String aName) {
            name.setEditable(false);
            name.setText( aName);
            PMManager.setup(this);
        }
    }
    
    /**
     * Model for the table
     */
    public static class MyListPM extends ListPM<MyRowPM> {    
        OperationPM moveUp = new OperationPM();
        OperationPM moveDown = new OperationPM();
        
        public MyListPM() {
            PMManager.setup(this);
        }
        
        /**
         * Move the selected elements up by one row.
         */
        @Operation
        public void moveUp() {
            // get all indices of the selected elements
            int[] index = getSelection().getIndexes();
            // for each element: swap it with the previous element
            for( int i=0; i<index.length; ++i) {
                if ( index[i] > 0) {
                    swap(index[i], index[i]-1);
                }
            }
        }
        /**
         * Returns true if the "moveUp" operation is allowed to be executed.
         * @return
         */
        @Validation(path="moveUp")
        public boolean canMoveUp() {
            return getSelection().isEmpty()==false && getSelection().getMinIndex()>0;
        }
        
        /**
         * Moves the selected elements down by one row.
         */
        @Operation
        public void moveDown() {
            // get all indices of the selected elements
            int[] index = getSelection().getIndexes();
            // for each element: swap it with the subsequent element
            for( int i=index.length-1; i>=0; --i) { // iterate elements in reverse order
                if ( index[i] < size()-1) {
                    swap(index[i], index[i]+1);
                }
            }
        }
        /**
         * Returns true if the "moveDown" operation is allowed to be executed.
         * @return
         */
        @Validation(path="moveDown")
        public boolean canMoveDown() {
            return getSelection().isEmpty()==false && getSelection().getMaxIndex()<size()-1;
        }
        
    }
    
    /**
     * GUI
     */
    public static class MyFrame extends JFrame {
        private ModelProvider localModelProvider = new ModelProvider();  // @wb:location=38,430
        private final JScrollPane scrollPane = new JScrollPane();
        private final BnTable bnTable = new BnTable();
        
        private final JPanel panel = new JPanel();
        private final BnButton btnUp = new BnButton();
        private final BnButton btnDown = new BnButton();

        public MyFrame() {
            super();
            setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            localModelProvider.setPresentationModelType(MyListPM.class);
            
            bnTable.setModelProvider(localModelProvider);
            bnTable.setPath( new Path("this"));
            bnTable.setColumns( new BnColumn[] {
                    new BnColumn( new Path("name"), "Name")
            });
            
            getContentPane().add(scrollPane, BorderLayout.CENTER);
            
            scrollPane.setViewportView(bnTable);
            
            getContentPane().add(panel, BorderLayout.NORTH);
            
            panel.add(btnUp);
            btnUp.setText("Move up");
            btnUp.setModelProvider(localModelProvider);
            btnUp.setPath( new Path("moveUp"));
            
            panel.add(btnDown);
            btnDown.setText("Move down");
            btnDown.setModelProvider(localModelProvider);
            btnDown.setPath( new Path("moveDown"));
            

            
            
            MyListPM myListPM = new MyListPM();
            // populate list
            for( int i=0;i<20; ++i) {
                myListPM.add( new MyRowPM( String.valueOf(i)));
            }
            myListPM.getSelection().addInterval(4, 5);
            localModelProvider.setPresentationModel(myListPM);
        
        }    
    }
}


```
