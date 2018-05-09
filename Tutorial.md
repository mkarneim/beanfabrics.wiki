With this tutorial we want to give you a detailed introduction to programming with the Beanfabrics framework.

## Goals 

You will learn
* how to divide the application into several layers
* how to implement a simple PM
* how to create a GUI
* how to bind view controls to PM components
* how to assemble the application

## Requirements 

To use the Beanfabrics framework you should have a good knowledge of Java programming and basic knowledge of the [Java Desktop technology](http://java.sun.com/javase/technologies/desktop/) (Swing). It is also helpful being familiar with the [MVC pattern](http://en.wikipedia.org/wiki/Model_View_Controller). To compile and run programs you need  [Java 5 (or a higher version)](http://java.com/download/index.jsp) and the [Beanfabrics library](http://www.beanfabrics.org/pub/download) in the classpath. Additionally, it will help (but is not a requirement) that you use an integrated development environment (IDE) like [Eclipse](http://www.eclipse.org) (or [NetBeans](http://www.netbeans.org)) with a [[GUI-Designer|GUI builder]].

## Topic: The Directory Viewer 

In this tutorial we will create a **Directory Viewer** component.
This is a component that lists the contents of a directory.

This screenshot shows the final component how it looks like on Mac OS X.

<img src="http://mkarneim.github.io/beanfabrics-javadocs/images/FileBrowserDialog01.png" alt="---!!!--- TODO include FileBrowserDialog01.png ---!!!---" width="600"/>

This simple user interface consists of a textfield and a table component.
* The textfield shows the path to a directory.
* The table shows the list of files contained in that directory, each row with icon, filename and size. By clicking on a table header you can sort the rows by the contents of that column.

# Implementation  

## The application architecture 

According to the Beanfabrics layered architecture we arrange the classes of our sample application as illustrated by the following object diagram:

<img src="http://mkarneim.github.io/beanfabrics-javadocs/images/Quickstart-layers.png" alt="---!!!--- TODO include Quickstart-layers.png ---!!!---" width="600"/>

This diagram shows all major classes of the sample application with their relationships, distributed over three separate layers. A _line_ represents an object reference from one class (thick end) to another (thin end). A _pen symbol_ indicates that the undelying class is custom made whereas all other classes belong to the standard Java library or the Beanfabrics library.

In the following three sections I will describe the tiers and their classes in detail.

## The application model 

The **application model** is the lowermost layer. It normally resides inside the **application tier** and contains classes that provide application services and data.

Our sample application - the Directory Viewer - needs to show information about the files in a directory. This includes filename, file icon and size. The application model can look like this:

<img src="http://mkarneim.github.io/beanfabrics-javadocs/images/Application-Tier.png" alt="---!!!--- TODO include Application-Tier.png ---!!!---" width="600"/>

The box on the left side represents the directory. The box on the right side represents all files contained in this directory.

To list its files we can use  [java.io.File](https://docs.oracle.com/javase/7/docs/api/java/io/File.html)_.listFiles()_. To read a file's name and size we also use methods of [java.io.File](https://docs.oracle.com/javase/7/docs/api/java/io/File.html).
Reading a file's icon requires some more code, so we have created a small utility class called _[[Quickstart_FileIconUtil|FileIconUtil]]_ that hides these implementation details. Internally it delegates calls to a [javax.swing.JFileChooser](https://docs.oracle.com/javase/7/docs/api/javax/swing/JFileChooser.html) object.

Now we know where the data comes from. Let's proceed to the next layer that uses this data and that prepares it for the GUI.

## The presentation model 

The **presentation model** (PM) is a composition of [[presentation model component|PM component]]s. It translates parts of the application model to its presentational form and handles user input events by invoking methods on the application model or other services.

As mentioned in the [[overview]] a PM component is a JavaBean that encapsules a specific detail of the application state. This includes some value, for example a simple text, as well as a validation state and - depending on the type - other typical attributes like "editable" and "mandatory". It provides methods for accessing, converting, formatting, and validating the content. It informs listeners about state changes and is implementing the [PresentationModel](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/PresentationModel.html) interface.

In this section we create the PM for the _DirectoryViewer_.

Let's have a look on the following diagram:

<img src="http://mkarneim.github.io/beanfabrics-javadocs/images/Presentation Model Tier.png" alt="---!!!--- TODO include Presentation Model Tier.png ---!!!---" width="600"/>

This is the structure of the PM of our sample application. The topmost box is a _DirectoryViewerPM_. This is the root PM component of the application. It directly or indirectly references all other PM components.

Here is a short description about these PM components:
* _[[Quickstart_DirectoryViewerPM|DirectoryViewerPM]]_: this is a custom PM component for our directory viewer. It reads a directory and fills the data into a _TextPM_ (directory path) and a _ListPM_ (list of files).
* [ListPM<FilePM>](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/ListPM.html): this is a standard PM component for a list of other PM objects. In this case we use it as a container for _FilePM_ objects.
* _[[Quickstart_FilePM|FilePM]]_: this is a custom PM component for a file (_java.io.File_). It reads the file attributes "name", "length", and "icon" and initializes the values of its child nodes.
* [TextPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/TextPM.html): a standard PM component for a text (_java.lang.String_)
* [IntegerPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/IntegerPM.html): a standard PM component for an integer number
* [IconPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/IconPM.html): a standard PM component for an icon (_javax.swing.Icon_)

Besides these components the Beanfabrics library offers a set of [prefabricated model components](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/package-summary.html) for general purpose that easily can be extended and combined for special purpose.

Let's go into detail and start with the _FilePM_.

### FilePM 

The _[[Quickstart_FilePM|FilePM]]_ is a custom PM component representing a _File_. In our application it is used as the model for a _table row_ (see [[#Description of the sample application|screenshot]] above). It has the properties "filename", "fileicon" and "filesize".

Creating this class and adding properties is as easy as this:


```java
public class FilePM extends AbstractPM { 
    TextPM filename = new TextPM();                
    IconPM fileicon = new IconPM();                
    IntegerPM filesize = new IntegerPM();        
    
    public FilePM() {                            
        PMManager.setup(this);                
    }
}


```


What are we doing here?
* We extend the class [AbstractPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/AbstractPM.html). This is the base class of all PM components in Beanfabrics.
* For each of the three relevant file attributes (filename, fileicon, filesize) we create a member field of an appropriate type.
* The call of [PMManager](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/PMManager.html)_.setup_ initializes this PM.

In this way we have defined the structure of the PM.

With the next step we configure the behavior of the child nodes.

Because we don't want the model to be editable within the GUI we add the following code to the constructor:

```java
filename.setEditable(false);                    
fileicon.setEditable(false);                    
filesize.setEditable(false);                    


```



The method _setEditable( boolean)_ defines if a model is editable within the GUI. View components have to comply with this attribute and prevent the user from entering data.

Additionally we want to format the filesize value accoring to the format "# Byte". We define the format by calling [IntegerPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/IntegerPM.html)_.setFormat(...)_.

```java
filesize.setFormat( new IntegerPM.Format(new DecimalFormat("# Byte")));        


```



Finally we add a method to set a _File_ object and to fill its properties with the appropriate values.

```java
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


```



This makes our _FilePM_ complete. We now can use it as a PM for a single table row.

Let's now proceed to the root PM of the application.

### DirectoryViewerPM 

The _[[Quickstart_DirectoryViewerPM|DirectoryViewerPM]]_ is the root node of this application's PM. It is the PM for the _[[Quickstart_DirectoryViewerPanel|DirectoryViewerPanel]]_ which I will describe later in detail. Just note now that that panel contains the textfield showing the directory path and the table with the list of files. When we create a _DirectoryViewerPM_ we must provide some PM components that can be bound to these GUI controls.

Let's see how we design the PM's structure accordingly:

```java
public class DirectoryViewerPM extends AbstractPM { 
    
    TextPM directoryPath = new TextPM(); 
    ListPM<FilePM> entries = new ListPM<FilePM>(); 
    
    public DirectoryViewerPM() {                
        PMManager.setup(this);                
    }                                             
    
    public DirectoryViewerPM(File dir) {     
        this();                                    
        setDirectory(dir);                        
    }                                            
}  


```



What are we doing here?
* Again we extend [AbstractPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/AbstractPM.html) as we have done with _FilePM_.
* We create two properties:
  * the field _directoryPath_ is a standard [TextPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/TextPM.html) that holds the directory path and later will be connected to the textfield in the GUI.
  * the field _entries_ is a standard [IListPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/ListPM.html) which is a list-like container for PM objects of the specified type. It provides the usual methods for adding, removing and getting elements. By implementing the [IListPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/IListPM.html) interface it can be used as a PM for the [BnTable](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/swing/table/BnTable.html) control. The generic type parameter is set to _FilePM_ which defines the list's element type.
* We create two constructors:
  * a default constructor that calls the [PMManager](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/PMManager.html) to setup this model.
  * a second constructor with a file parameter that points to the directory to read. It's more convenient to create and populate the PM with a single statement.

The job of _setDirectory( File )_ is to read the directory's name and children, and to populate the model, that means to create child nodes for every file and fill them with the relevant values. Let's see how this is done:

```java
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


```



What are we doing here?
* We assign the directory's file path to the "directoryPath"'s text attribute.
* We read the directory's file list
* and for each file
  * we create an _FilePM_ model object
  * set the file into the model
  * and add it as an element to "entries"

With that we know the complete application's presentation model.

For creating the visual part of the GUI let's proceed to the topmost layer. There we will see how we can bind view components to PM components.

## The presentation view 

The **presentation view** is the other layer (besides the presentation model) inside the _presentation tier_ and is the topmost layer of this application. As the name suggests it essentially contains [[presentation view component]]s.

The following diagram shows the components we use in our sample application:

<img src="http://mkarneim.github.io/beanfabrics-javadocs/images/View Tier.png" alt="---!!!--- TODO include View Tier.png ---!!!---" width="600"/>

Let's see what they are doing:
*  _[[Quickstart_DirectoryViewerPanel|DirectoryViewerPanel]]_: this is a custom extension of [JPanel](https://docs.oracle.com/javase/7/docs/api/javax/swing/JPanel.html) and is declared as a view on the _[[Quickstart_DirectoryViewerPM|DirectoryViewerPM]]_. It contains the following GUI controls.
*  [BnTextField](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/swing/BnTextField.html): this is an extension of [JTextField](https://docs.oracle.com/javase/7/docs/api/javax/swing/JTextField.html) and is declared as a view on a [ITextPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/ITextPM.html).
*  [BnTable](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/swing/table/BnTable.html): this is an extension of [JTable](https://docs.oracle.com/javase/7/docs/api/javax/swing/JTable.html) and is declared as a view on a [IListPM](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/IListPM.html). Every element of that list is rendered as a table row.

Let's go into detail and start with the _DirectoryViewerPanel_.

### DirectoryViewerPanel 

As mentioned before, the _[[Quickstart_DirectoryViewerPanel|DirectoryViewerPanel]]_ is a view on the _[[Quickstart_DirectoryViewerPM|DirectoryViewerPM]]_. Its job is to show the state of the assigned  _DirectoryViewerPM_ on the GUI.

To achive that we have to implement the generic [View](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/View.html) interface with the appropriate generic type argument.

Let's see how we can do that:

```java
public class DirectoryViewerPanel extends JPanel implements View<DirectoryViewerPM> { 


```



The _View_ interface declares a generic type parameter _M_ that must be set to a concrete model class. That means that an instance of this panel can be bound to a PM of that given type.

This interface requires us to implement a setter and a getter method for the model object. We can do this easily by delegating the method call to a [ModelProvider](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/ModelProvider.html) object:

```java
                                                    
ModelProvider localProvider = new ModelProvider();  
                                                        
/** {@inheritDoc} */                                    
public void setPresentationModel(DirectoryViewerPM pModel) {     
    // set the model...                                   
    localProvider.setPresentationModel(pModel);                     
}                                                        
                                                        
/** {@inheritDoc} */                                    
public DirectoryViewerPM getPresentationModel() {                
    return localProvider.getPresentationModel();                    
}                                                        


```



The [ModelProvider](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/ModelProvider.html) is a convenient little helper for us. It is a container for a [PresentationModel](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/model/PresentationModel.html) object. Basically its job is to inform about changes on the model and its decendent nodes. To get informed about changes on a specific node you can register a [ModelProviderListener](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/event/ModelProviderListener.html). It will listen for changes on each node of the specified [Path](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/Path.html). This listener will be informed whenever any of these nodes is changing.

Now we can create two specialized view components, a textfield and a table, that render two different parts of the PM:

```java
// the textfield for the directory path                      
BnTextField tfLocation = new BnTextField();            
// the table for the file listing                      
BnTable tblEntries = new BnTable();                    
                                                    
public DirectoryViewerPanel() {                            
    // bind the view components to the model provider:      
    // first the textfield ...                              
    tfLocation.setModelProvider(localProvider);            
    tfLocation.setPath(new Path("this.directoryPath"));    
                                                        
    // ... and then the table                              
    tblEntries.setModelProvider(localProvider);            
    tblEntries.setPath(new Path("this.entries"));        


```



To register a view component for changes on a PM we set the attributes "modelProvider" and "path". The textfield _tfLocation_ is now bound to the _TextPM_ at the path _"this.directoryPath"_. And the table _tblEntries_ is bound to the _ListPM_ at the path _"this.entries"_, which contains a list of _FilePM_ objects.

Additionally we have to configure the table columns by setting an array of [BnColumn](http://mkarneim.github.io/beanfabrics-javadocs/current/org/beanfabrics/swing/table//BnColumn.html) objects. For each column we define the relative path from a _FilePM_ to the node with the required value as well as the column header, and optionally the initial column width.


```java
// configure the table how to map the columns                                        
tblEntries.setColumns(                                                              
        new BnColumn[] {                                                          
                new BnColumn(new Path("this.fileicon"), " ", 25)                
                , new BnColumn(new Path("this.filename"), "File")                
                , new BnColumn(new Path("this.filesize"), "Size")                
                }                                                                
        );                                                                        


```



What are we doing here?
* We confgure the table to show three columns:
  * The first column shows the file icon and has an empty (" ") header. The initial column width is 25 pixel.
  * The second column shows the filename. The header is "File".
  * The last column shows the file size. The header is "Size".

The following code does the graphical component layout:


```java
// configure the table look                                                          
tblEntries.setIntercellSpacing(new Dimension(0,0));                                
tblEntries.setGridColor(Color.white);                                            
                                                                                
// then do the layout ...                                                                                                        
                                                                                
setLayout( new BorderLayout());                                                    
                                                                                
JPanel headerPanel = new JPanel();                                                
headerPanel.setLayout( new BorderLayout());                                        
headerPanel.add(tfLocation, BorderLayout.CENTER);                                
add(headerPanel, BorderLayout.NORTH);                                            
                                                                                
JPanel centerPanel = new JPanel();                                                
centerPanel.setLayout( new BorderLayout());                                        
JScrollPane scrollPane = new JScrollPane();                                        
scrollPane.getViewport().add(tblEntries);                                        
scrollPane.getViewport().setBackground(Color.white);                            
centerPanel.add(scrollPane, BorderLayout.CENTER);                                
centerPanel.setBorder( new EmptyBorder(8,8,8,8));                                
add(centerPanel, BorderLayout.CENTER);                                            


```



So, what is left to do?

## The application 

To finish the application we solely need a class that combines the components from the different layers and some _main_ method.

### DirectoryViewer 

The _[[Quickstart_DirectoryViewer|DirectoryViewer]]_ combines a _[[Quickstart_DirectoryViewerPanel|DirectoryViewerPanel]]_, a _[[Quickstart_DirectoryViewerPM|DirectoryViewerPM]]_ and a _File_.

Let's have a look at the following diagram:

<img src="http://mkarneim.github.io/beanfabrics-javadocs/images/DirectoryViewer-Component.png" alt="---!!!--- TODO include DirectoryViewer-Component.png ---!!!---" width="600"/>

The _DirectoryViewer_ has references to a view (_DirectoryViewerPanel_), a presentation model (_ DirectoryViewerPanel_) and some data (_File_).
It assigns the data to the model, and the model to the view.

Look how this is done in code:

```java
public class DirectoryViewer {                                         
                                                                    
    // Create the model                                                 
    DirectoryViewerPM model = new DirectoryViewerPM();        
    // Create the view                                                  
    DirectoryViewerPanel view = new DirectoryViewerPanel();            
    // Create a window for the view                                      
    JFrame frame = new JFrame();                                    
                                                                    
    public DirectoryViewer() {                                        
                                                                    
        // bind the view directly to the model                         
        view.setPresentationModel(model);                                        
                                                                    
        // place the view inside the window                              
        frame.add( view, BorderLayout.CENTER);                        
                                                                    
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);        
        frame.pack();                                                
        frame.setLocationRelativeTo( null);                            
    }                                                                
                                                                    
    public void show(File dir) {                                    
        // put the data into the model                                  
        model.setDirectory(dir);                                    
        // show the window                                              
        frame.setVisible(true);                                        
                                                                    
    }                                                                
} 


```



And this is how we can start the application:


```java
public static void main(String args[]) throws Exception { 
    UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName()); 
    // Create the application and show the data from the user's home directory    
    new DirectoryViewer().show(new File(System.getProperty("user.home"))); 
    
}


```



## All classes together 

Here is a list of all self-made classes of this sample application:
* _[[Quickstart_FileIconUtil|FileIconUtil]]_
* _[[Quickstart_FilePM|FilePM]]_
* _[[Quickstart_DirectoryViewerPM|DirectoryViewerPM]]_
* _[[Quickstart_DirectoryViewerPanel|DirectoryViewerPanel]]_
* _[[Quickstart_DirectoryViewer| DirectoryViewer]]_

# See also  
* For further information about the Beanfabrics framework please read the [[overview]].
* For sample code please see the [[demo applications]] and the [[examples|example section]] .
