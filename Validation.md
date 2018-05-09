Beanfabrics provides an easy-to-use framework for **validating** input data.

Any PM component can be configured with a set of validation rules. These rules are evaluated whenever the PM or one of its siblings has been changed, and produce a validation state. This state is stored in the PM and can be queried by application code. For example most of the GUI components show the validation state of its bound PM component with a small red overlay icon.

<img src="http://mkarneim.github.io/beanfabrics-javadocs/images/ValidationOverlayIcon.png" alt="---!!!--- TODO include ValidationOverlayIcon.png ---!!!---" width="600"/>

## How to define a validation rule? 

Validation rules can be defined
1. by [Using the @Validation annotation](#using-the-validation-annotation)
1. or by [Using the Validator API](#using-the-validator-api)

### Using the @Validation annotation 

In the following example we define a PM that accepts a positive integer number.


```java

package wiki.validation.anno;

import org.beanfabrics.model.IntegerPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.support.Validation;

public class PositiveIntegerPM extends IntegerPM {
    
    public PositiveIntegerPM() {
        PMManager.setup(this);
    }

    @Validation
    public boolean isPositive() {
        return this.getBigInteger().signum() > 0;
    }

}


```


By extending [IntegerPM](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/model/IntegerPM.html) this class inherits the standard validation rules for integer numbers. These rules already validate that the value is numerical and has no places after the decimal point. To narrow these constraints to positive numbers, this class defines a new validation method _isPositive()_. By annotating this method with [@Validation](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/support/Validation.html) it will be appended to the end of the existing rules inherited from _IntegerPM_ during the process of _PMManager.setup(this)_.

The following code illustrates the behaviour of _PositiveIntegerPM_.


```java
PositiveIntegerPM model = new PositiveIntegerPM();                                      
model.setText("1234");                                                                  
System.out.println(model.getText()+(model.isValid()?" is ":" is not ")+"valid");        
                                                                                        
model.setText("-1234");                                                                 
System.out.println(model.getText()+(model.isValid()?" is ":" is not ")+"valid");        


```



This is the output:
<pre>
1234 is valid
-1234 is not valid
</pre>

### Using the Validator API 

The same result can be achived by calling the [Validator](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/validation/Validator.html) API directly.


```java

package wiki.validation.api;

import org.beanfabrics.model.IntegerPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.validation.ValidationRule;
import org.beanfabrics.validation.ValidationState;

public class PositiveIntegerPM extends IntegerPM {
    
    public PositiveIntegerPM() {
        PMManager.setup(this);
        
        this.getValidator().add( new ValidationRule() {        
            public ValidationState validate() {
                if ( !isPositive()) {
                    return new ValidationState("This value is not positive"); 
                }
                return null;
            }
        });
    }
    
    public boolean isPositive() {
        return this.getBigInteger().signum() > 0;
    }

}


```



The difference to the previous example is that the validation rule is manually defined and added to the _Validator_. It has to conform with the [ValidationRule](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/validation/ValidationRule.html) interface and return a [ValidationState](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/validation/ValidationState.html) object to indicate that the validation failed, or _null_ if it passed.