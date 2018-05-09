```java

package wiki.quickstart;

import java.io.File;
import java.text.DecimalFormat;

import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.IconPM;
import org.beanfabrics.model.IntegerPM;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.model.PMManager;
/**
 * Presentation model for a {@link File} object.
 */
public class FilePM extends AbstractPM { 
    TextPM filename = new TextPM();                
    IconPM fileicon = new IconPM();                
    IntegerPM filesize = new IntegerPM();        
    
    public FilePM() {                            
        PMManager.setup(this);                
        filename.setEditable(false);                    
        fileicon.setEditable(false);                    
        filesize.setEditable(false);                    
        filesize.setFormat( new IntegerPM.Format(new DecimalFormat("# Byte")));        
    }

    public void setFile( File f) {                                        
        // set filename 
        filename.setText(f.getName());                                        
        // set file icon 
        fileicon.setIcon( FileIconUtil.get().getIcon(f));                   
        // set file size 
        if ( f.isDirectory()) {                                            
            filesize.setText("");                                            
        } else {                                                        
            filesize.setLong(f.length());                                    
        }                                                                
    }                                                                    

}


```
