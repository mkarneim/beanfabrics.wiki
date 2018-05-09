```java

package wiki.snippets;

import java.util.Date;

import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.DatePM;
import org.beanfabrics.model.DecimalPM;
import org.beanfabrics.model.IntegerPM;
import org.beanfabrics.model.OperationPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.support.Operation;
import org.beanfabrics.support.Validation;
/**
 * This sample demonstrates some features of the validation framework.
 * <p>
 * Q: How can I enable/disable an operation dependent on the validation state of the other
 * properties of myModel?
 * <p>
 * A: Use myModel.isValid(). This returns true only if all direct and transitive properties
 * of myModel, which are not of type IOperationPM, are valid.
 *    
 */
public class Sample018 {
    /**
     * The Controller is the interface for the service that can create an activity.  
     * (Not implemented in this sample)
     */
    interface Controller {
        void createActivity( Date date, String description, double duration, long projectId);
    }
    
    /**
     * The ActivityCreatorPM is the presentation model for creating an activity.
     */
    static class ActivityCreatorPM extends AbstractPM {
        Controller controller;
        
        DatePM date = new DatePM();
        TextPM description = new TextPM();
        DecimalPM duration = new DecimalPM();
        IntegerPM projectId = new IntegerPM();
        
        OperationPM create = new OperationPM();
        
        public ActivityCreatorPM() {
            date.setMandatory(true);
            description.setMandatory(true);
            duration.setMandatory(true);
            projectId.setMandatory(true);
            PMManager.setup(this);
        }
        
        public void setController( Controller aController) {
            this.controller = aController;
            this.revalidateProperties(); // force the revalidation of all properties of this PM
        }
        
        @Operation
        public void create() {
            this.controller.createActivity(date.getDate(), description.getText(), duration.getDouble(), projectId.getLong());
        }
        
        /**
         * This is the validaton rule for the "create" operation.
         * @return true, if "create" is valid and can be executed.
         */
        @Validation(path="create")
        public boolean canCreate() {
            if ( controller == null) {
                return false;
            }
            /*
             * The following is true if all properties 
             * which are directly or transitivly contained in this ActivityCreatorPM
             * and are not of type IOperationPM are valid.
             */
            return this.isValid();  
        }
        
    }
    
    
    /**
     * This program is playing with ActivityCreatorPM
     */
    public static void main(String[] args) {
        // Create the model
        ActivityCreatorPM model = new ActivityCreatorPM();
        model.setController( new Controller() {        
            public void createActivity(Date date, String description, double duration, long projectId) {
                // TODO implement         
            }
        });
        
        // 1st test
        // "create" should be invalid since there are mandatory properties without values
        System.out.println("1: model.create.isValid()="+model.create.isValid());
        
        // 2nd test
        // let's fill out the form completely
        model.date.setDate( new Date()); // today
        model.description.setText("learning validation");
        model.duration.setDouble(2.5);
        model.projectId.setInteger(12345);
        // "create" should be valid now
        System.out.println("2: model.create.isValid()="+model.create.isValid());
        
        // 3rd test
        model.projectId.setText("some text");
        // "create" should be invalid since "projectId" is invalid (the value is not an integer number)
        System.out.println("3: model.create.isValid()="+model.create.isValid());
        
    }
    
    
}


```
