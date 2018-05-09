The **presentation model** is the logical part of the user interface. It is a tree-like combination of [[presentation model component]]s. It represents the state of your application's user interface in a manner that is independent from a concrete GUI framework like Swing or SWT.

## Example 

Let's see how to create the presentation model for the following login dialog (see class _[[Login_LoginDialog|LoginDialog]]_).

<img src="http://mkarneim.github.io/beanfabrics-javadocs/images/LoginDialog.png" alt="---!!!--- TODO include LoginDialog.png ---!!!---" width="600"/>

Create a new class named _[[Login_LoginPM|LoginPM]]_. Give the source file the following contents:


```java
public class LoginPM extends AbstractPM {     
                                            
    TextPM username = new TextPM();            
    TextPM password = new TextPM();            
                                            
    OperationPM login = new OperationPM();    
                                            
    public LoginPM() {                        
        username.setMandatory(true);        
        password.setMandatory(true);        
        PMManager.setup(this);                
    }                                        
                                            
    @Operation                                
    public void login() {                    
        System.out.println(                    
                "sending username="            
                +username.getText()            
                +", password="                
                +password.getText());        
    }                                        
                                            
    @Validation(path="login")                
    public boolean isLoginValid() {            
        return username.isValid()            
        && password.isValid();                
    }                                        
                                            
}                                            


```



This simple class is the root node of the presentation model for the _LoginDialog_. It is a subclass of [AbstractPM](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/model/AbstractPM.html) which implements the [PresentationModel](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/model/PresentationModel.html) interface. 

This class defines 3 properties: _username_, _password_ and _login_. These three fields are instances of [PresentationModel](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/model/PresentationModel.html). They will be detected by the [PMManager](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/model/PMManager.html) (see [PMManager.setup( this)](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/model/PMManager.html)) and can be bound to view components. The fields _username_ and _password_ are instances of [TextPM](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/model/TextPM.html). This is the standard presentation model for text values (java.lang.String). Both fields are configured as _mandatory_ which tells Beanfabrics to mark them as invalid when they contain no value. The field _login_ is an instance of [OperationPM](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/model/OperationPM.html) which is the standard presentation model for an _action_ that can be invoked from the GUI.

This class also defines two methods: _login()_ and _isLoginValid()_. The _login()_ method is annoteded with _@Operation_ to tell the _PMManager_ to bind it as an [ExecutionMethod](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/model/ExecutionMethod.html) to the _login_ field. This method will be called when the user clicks on the "Login" button. The _isLoginValid()_ method is annotated with _@Validation_ to tell the _PMManager_ to bind it as an [ValidationRule](http://mkarneim.github.io/beanfabrics-javadocs/current/index.html?org/beanfabrics/validation/ValidationRule.html) to the _login_ field. This method will be called whenever this presentation model changes. The result defines if this operation is enabled or not.