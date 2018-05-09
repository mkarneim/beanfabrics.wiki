```java

package wiki.quickstart;

import java.io.File;
import java.lang.reflect.UndeclaredThrowableException;

import javax.swing.Icon;
import javax.swing.JFileChooser;
import javax.swing.LookAndFeel;
import javax.swing.UIManager;

/**
 * Utility class for getting a OS-specific Icon for a given File.
 * 
 */
public class FileIconUtil { 
    private static FileIconUtil INSTANCE;
    public static synchronized FileIconUtil get() {
        if ( INSTANCE == null) {
            INSTANCE = new FileIconUtil();
        }
        return INSTANCE;
    }
    
    private final JFileChooser jFileChooser = createJFileChooser(); 
    
    public FileIconUtil() {         
    }
    
    
    public Icon getIcon( File file) {       
        return jFileChooser.getIcon(file);  
    }                                       
    
    private JFileChooser createJFileChooser() {
        try {
            LookAndFeel oldLAF = UIManager.getLookAndFeel();
            UIManager.setLookAndFeel( UIManager.getSystemLookAndFeelClassName());
            JFileChooser result = new JFileChooser();
            UIManager.setLookAndFeel(oldLAF);
            return result;
        } catch (RuntimeException e) {
            throw e;
        } catch (Exception e) {
            throw new UndeclaredThrowableException(e);
        }
    }

}


```
