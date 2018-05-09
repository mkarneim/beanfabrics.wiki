```java

package wiki.snippets;

import java.io.File;
import java.util.Date;

import javax.swing.JFrame;
import javax.swing.JScrollPane;

import org.beanfabrics.Path;
import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.DatePM;
import org.beanfabrics.model.IntegerPM;
import org.beanfabrics.model.ListPM;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.swing.table.BnColumn;
import org.beanfabrics.swing.table.BnTable;

/**
 * Sample for using a BnTable. The table lists the contents of the user's home directory.
 */
public class Sample009 {
    public static void main(String[] args) {
        // the BnTable is a View on a IListPM
        
        // Define a model for a table row representing a file
        class FilePM extends AbstractPM {
            TextPM name = new TextPM();
            IntegerPM size = new IntegerPM();
            DatePM lastModified = new DatePM();
            
            public FilePM(File file) {
                PMManager.setup(this);
                name.setEditable(false);
                size.setEditable(false);
                lastModified.setEditable(false);
                setFile( file);
            }
            
            public void setFile(File file) {
                this.name.setText(file.getName());
                this.size.setLong(file.length());
                this.lastModified.setDate( new Date(file.lastModified()));
            }
        }
        
        // Define a model for the table representing a list of files in a directory
        class DirectoryPM extends ListPM<FilePM> {
            public DirectoryPM(File dir) {
                PMManager.setup(this);
                this.setDirectory(dir);
            }
            
            public void setDirectory(File dir) {
                for( File file: dir.listFiles()) {
                    FilePM fileCell = new FilePM(file);
                    this.add(fileCell);
                }
            }
        }
        
        // Create a model instance
        DirectoryPM directoryPm = new DirectoryPM(new File( System.getProperty("user.home")));
        
        // Create the BnTable and bind it to the model
        BnTable bnTable = new BnTable();
        bnTable.setPresentationModel(directoryPm);
        // Define the visible columns
        bnTable.setColumns( new BnColumn[] {
                new BnColumn(new Path("name"), "Filename"),
                new BnColumn(new Path("size"), "Size", 80, true),
                new BnColumn(new Path("lastModified"), "Last Modified", 80, true)
        });
        
        // show the table inside a frame
        JFrame frame = new JFrame("Using BnTable");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.add( new JScrollPane( bnTable));
        frame.setSize(300, 300);
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
    }
}


```
