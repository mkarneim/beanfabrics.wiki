```java

package wiki.quickstart;

import java.awt.BorderLayout;
import java.awt.Color;
import java.awt.Dimension;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;

import javax.swing.JPanel;
import javax.swing.JScrollPane;
import javax.swing.border.EmptyBorder;

import org.beanfabrics.ModelSubscriber;
import org.beanfabrics.ModelProvider;
import org.beanfabrics.IModelProvider;
import org.beanfabrics.Link;
import org.beanfabrics.Path;
import org.beanfabrics.View;
import org.beanfabrics.swing.BnTextField;
import org.beanfabrics.swing.table.BnColumn;
import org.beanfabrics.swing.table.BnTable;

public class DirectoryViewerPanel extends JPanel implements View<DirectoryViewerPM> { 
                                                        
    ModelProvider localProvider = new ModelProvider();  
    // define view sub components ...                         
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
        // configure the table how to map the columns                                        
        tblEntries.setColumns(                                                              
                new BnColumn[] {                                                          
                        new BnColumn(new Path("this.fileicon"), " ", 25)                
                        , new BnColumn(new Path("this.filename"), "File")                
                        , new BnColumn(new Path("this.filesize"), "Size")                
                        }                                                                
                );                                                                        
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
    }

                                                            
    /** {@inheritDoc} */                                    
    public void setPresentationModel(DirectoryViewerPM pModel) {     
        // set the model...                                   
        localProvider.setPresentationModel(pModel);                     
    }                                                        
                                                            
    /** {@inheritDoc} */                                    
    public DirectoryViewerPM getPresentationModel() {                
        return localProvider.getPresentationModel();                    
    }                                                        

} 


```
