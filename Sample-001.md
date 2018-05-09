```java

package wiki.snippets;

import java.beans.PropertyChangeEvent;
import java.beans.PropertyChangeListener;
import java.util.Date;

import org.beanfabrics.model.DatePM;
import org.beanfabrics.model.IntegerPM;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.model.PresentationModel;

/**
 * Demonstrating that {@link PresentationModel} components fire {@link PropertyChangeEvent}s.
 */
public class Sample001 {
    public static void main(String[] args) {
            // create a listener for PropertyChangeEvents that prints the event to System.out
            PropertyChangeListener listener = new PropertyChangeListener() {            
                public void propertyChange(PropertyChangeEvent evt) {            
                    System.out.println(                                            
                            "changed '"+evt.getPropertyName()+"' property"        
                            +" of " +evt.getSource()                            
                            +" from '"+evt.getOldValue()+"'"                    
                            +" to '"+evt.getNewValue()+"'"                        
                    );                                                            
                }                                                                
            };                                                                            
            
            
            // create a TextPM                      
            TextPM textmodel = new TextPM();            
            // add the listener
            textmodel.addPropertyChangeListener(listener);
            // set some text
            textmodel.setText("Hello");
            // disable editing for gui
            textmodel.setEditable(false);
            // enable again
            textmodel.setEditable(true);
            
                                                         
            // create an IntegerPM  
            IntegerPM intmodel = new IntegerPM();     
            // add the listener
            intmodel.addPropertyChangeListener(listener);
            // set content as text
            intmodel.setText("1234");
            // get content as integer
            int intValue = intmodel.getInteger();
            // set invalid content
            intmodel.setText("illegal value");
            // set content as integer
            intmodel.setInteger(1000);
            
            
            // DatePM contains a text formatted as a date 
            DatePM datemodel = new DatePM();
            // add the listener
            datemodel.addPropertyChangeListener(listener);
            // set content as date
            datemodel.setDate( new Date());
            // get content as formatted text
            String dateString = datemodel.getText();    

    }
}


```
