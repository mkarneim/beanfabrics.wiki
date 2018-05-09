```java

package wiki.snippets;

import java.awt.BorderLayout;

import javax.swing.JFrame;
import javax.swing.JScrollPane;

import org.beanfabrics.Binder;
import org.beanfabrics.Path;
import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.IntegerPM;
import org.beanfabrics.model.OperationPM;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.support.Operation;
import org.beanfabrics.support.OnChange;
import org.beanfabrics.swing.BnButton;
import org.beanfabrics.swing.BnTextArea;
import org.beanfabrics.swing.BnTextField;
/**
 * A simple text editor demonstrating an alternative way 
 * to bind GUI elements to models using the {@link Binder}.
 */
public class Sample006 {
    public static void main(String[] args) {
        
        // define the model for the text editor
        class TextEditorPM extends AbstractPM {
            TextPM content = new TextPM();
            OperationPM clear = new OperationPM();
            IntegerPM numOfChars = new IntegerPM();
            
            public TextEditorPM() {
                PMManager.setup(this);
                numOfChars.setEditable(false);
                content.setText("Lorem ipsum dolor sit amet, consectetuer adipiscing elit."
                        + " Phasellus ligula velit, iaculis ac, rutrum eget, luctus"
                        + " non, dolor. Pellentesque nibh pede, nonummy ac, molestie"
                        + " fermentum, ultrices nec, urna. Proin tincidunt. Duis"
                        + " egestas consectetuer eros. Ut leo. Lorem ipsum dolor sit amet,"
                        + " consectetuer adipiscing elit. Nam pellentesque, odio sit amet"
                        + " ullamcorper viverra, turpis magna imperdiet dolor, eget suscipit"
                        + " ligula ante a ligula. Donec vestibulum tortor eu dolor blandit"
                        + " suscipit. Suspendisse potenti. Vestibulum justo lectus, suscipit"
                        + " et, eleifend sed, pretium quis, enim. Maecenas bibendum, lectus"
                        + " sed pharetra scelerisque, mauris elit semper erat, id ultricies"
                        + " enim felis vel magna. Nam ornare neque et eros. Praesent eleifend.");
            }
            @Operation
            public void clear() {
                content.setText(null);
            }
            @OnChange(path="content")
            void updateNumOfChars() {
                this.numOfChars.setInteger( content.getText().length());
            }
        }
        
        // create a model instance
        TextEditorPM model = new TextEditorPM();
        
        // create the GUI elements
        BnButton btn = new BnButton();
        btn.setText("Clear");
        BnTextArea textArea = new BnTextArea();
        textArea.setLineWrap(true);
        BnTextField tf = new BnTextField();
        
        // place the GUI elements on a window
        JFrame frame = new JFrame("Text Editor");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.add(btn, BorderLayout.NORTH);
        frame.add( new JScrollPane(textArea), BorderLayout.CENTER);
        frame.add(tf, BorderLayout.SOUTH);
        frame.setSize(300, 300);
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
        
        // bind the GUI elements to the model using the Binder
        Binder.bind(btn, model, new Path("this.clear"));
        Binder.bind(textArea, model, new Path("this.content"));
        Binder.bind(tf, model, new Path("numOfChars"));
    }
}


```
