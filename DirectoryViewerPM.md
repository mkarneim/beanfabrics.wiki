```java

package wiki.quickstart;

import java.io.File;

import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.ListPM;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.model.PMManager;
/**
 * Presentation model for the directory viewer.
 * 
 * @see DirectoryViewerPanel
 */
public class DirectoryViewerPM extends AbstractPM { 
    
    /**
     * This pM contains the current directory's path.
     */
    TextPM directoryPath = new TextPM(); 
    /**
     * This pM contains cells for each file in the current directory.
     */
    ListPM<FilePM> entries = new ListPM<FilePM>(); 
    
    /**
     * Creates a new DirectoryViewerPM 
     */
    public DirectoryViewerPM() {                
        PMManager.setup(this);                
    }                                             
    
    /**
     * Creates a new DirectoryViewerPM for the given directory.
     * @param dir the directory
     */
    public DirectoryViewerPM(File dir) {     
        this();                                    
        setDirectory(dir);                        
    }                                            
    
    /**
     * Sets the current directory.
     * @param dir
     */
    public void setDirectory(File dir) {                     
        // set directory path                                  
        directoryPath.setText(dir.getAbsolutePath());        
        // load directory list                                  
        File[] files = dir.listFiles();                        
        // remove old entries (if any)                          
        entries.clear();                                    
        // add new entries                                         
        for( File file: files) {                            
            FilePM newEntry = new FilePM();                
            newEntry.setFile(file);                            
            entries.add(newEntry);                            
        }                                                    
    }                                                         
    
}  


```
