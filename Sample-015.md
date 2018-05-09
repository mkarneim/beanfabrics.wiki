```java

package wiki.snippets;

import java.awt.BorderLayout;
import java.awt.Dimension;
import java.awt.EventQueue;
import java.io.File;

import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.swing.JScrollPane;
import javax.swing.UIManager;

import org.beanfabrics.ModelProvider;
import org.beanfabrics.Path;
import org.beanfabrics.View;
import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.IconTextPM;
import org.beanfabrics.model.IntegerPM;
import org.beanfabrics.model.MapPM;
import org.beanfabrics.model.OperationPM;
import org.beanfabrics.model.SortKey;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.support.Operation;
import org.beanfabrics.swing.BnMouseClickAction;
import org.beanfabrics.swing.table.BnColumn;
import org.beanfabrics.swing.table.BnTable;
/**
 * This sample contains an application for browsing the local file system.
 */
public class Sample015 {
    
    public static void main(String[] args) throws Exception {
        UIManager.setLookAndFeel( UIManager.getSystemLookAndFeelClassName());
        
        EventQueue.invokeLater( new Runnable() {
            public void run() {
                DirectoryViewer directoryViewer = new DirectoryViewer();
                directoryViewer.open( new File( System.getProperty("user.home")));
            }
        });
    }
    
    /**
     * The directory viewer
     */
    private static class DirectoryViewer {
        private final DirectoryViewerPM model = new DirectoryViewerPM();
        private final DirectoryViewerPanel view = new DirectoryViewerPanel();
        private final JFrame frame = new JFrame("Directory Viewer");

        public DirectoryViewer() {
            view.setPresentationModel(model);
            
            frame.add(view);
            frame.setSize(400, 500);
            frame.setLocationRelativeTo(null);
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        }

        public void open(File directory) {
            model.setDirectory(directory);
            frame.setVisible(true);
        }
    }


    /**
     * The model for the directory viewer.
     */
    private static class DirectoryViewerPM extends AbstractPM {
        private File directory;
        protected final MapPM<File,FilePM> files = new MapPM<File,FilePM>();
        protected final OperationPM enterSelectedDirectory = new OperationPM();
        
        public DirectoryViewerPM() {
            PMManager.setup(this);
        }

        public void setDirectory(File aDirectory) {
            if (aDirectory.isDirectory() == false) {
                throw new IllegalArgumentException("Not a directory: " + aDirectory.getAbsolutePath());
            }
            directory = aDirectory;
            refresh();
        }
        
        public File getDirectory() {
            return this.directory;
        }
        
        @Operation
        public void enterSelectedDirectory() {
            // get the topmost selected file
            File nextDir = files.getSelectedKeys().getFirst();
            
            if ( nextDir.isDirectory()) {
                // store the current directory
                File previousDir = this.getDirectory();
                // set the next directory
                this.setDirectory( nextDir);
                
                if ( this.files.containsKey( previousDir)) {
                    // select the previous directory
                    this.files.getSelectedKeys().add(previousDir);
                }
            }
        }
        
        void refresh() {
            files.clear();
            // add a row for parent dir (if any)
            File parent = directory.getParentFile();
            if ( parent != null) {
                FilePM parentEntry = new FilePM(parent);
                parentEntry.name.setText("..");
                files.put(parent, parentEntry);
            }
            // add rows for all (not hidden) files
            for (File file : directory.listFiles()) {
                if ( file.isHidden()==false) {
                    files.put(file, new FilePM(file));
                }
            }
            
            // initially sort files by file type (ascending) followed by file name (ascending)
            files.sortBy(new SortKey(true, new Path("type")), new SortKey(true, new Path("name")));
        }
    }
    
    
    /**
     * A pM for a {@link File} object used as an entry inside the list of files.
     */
    private static class FilePM extends AbstractPM {
        protected final IconTextPM name = new IconTextPM();
        protected final TextPM type = new TextPM();
        protected final IntegerPM size = new IntegerPM();

        public FilePM() {
            PMManager.setup(this);
            name.setEditable(false);
            type.setEditable(false);
            size.setEditable(false);
        }

        public FilePM(File file) {
            this();
            setFile(file);
        }

        public void setFile(File file) {
            name.setText(file.getName());
            
            if ( file.isDirectory()) {
                this.name.setIcon(UIManager.getIcon("FileView.directoryIcon"));
                type.setText( "Directory");
                size.setLong( null);
            } else {
                this.name.setIcon(UIManager.getIcon("FileView.fileIcon"));
                type.setText( "File");
                size.setLong( file.length());
            }
        }
    }
    

    /**
     * The view.
     */
    private static class DirectoryViewerPanel extends JPanel implements View<DirectoryViewerPM> {
        private BnTable bnTable;
        private BnMouseClickAction enterDirectoryAction;
        private JScrollPane scrollPane;
        private ModelProvider localModelProvider;

        public DirectoryViewerPanel() {
            setLayout(new BorderLayout());
            add(getScrollPane(), BorderLayout.CENTER);
            
        }

        public DirectoryViewerPM getPresentationModel() {
            return getLocalModelProvider().getPresentationModel();
        }

        public void setPresentationModel(DirectoryViewerPM pModel) {
            getLocalModelProvider().setPresentationModel(pModel);
        }

        private ModelProvider getLocalModelProvider() {
            if (localModelProvider == null) {
                localModelProvider = new ModelProvider(); // @wb:location=42,439
                localModelProvider.setPresentationModelType(DirectoryViewerPM.class);
            }
            return localModelProvider;
        }

        private JScrollPane getScrollPane() {
            if (scrollPane == null) {
                scrollPane = new JScrollPane();
                scrollPane.setViewportView(getBnTable());
                scrollPane.getViewport().setBackground( getBnTable().getBackground());
            }
            return scrollPane;
        }

        private BnTable getBnTable() {
            if (bnTable == null) {
                bnTable = new BnTable();
                bnTable.setRowHeight( bnTable.getRowHeight()+2);
                bnTable.setGridColor( bnTable.getBackground());
                bnTable.setIntercellSpacing( new Dimension(0,0));
                bnTable.setModelProvider(getLocalModelProvider());
                bnTable.setPath(new org.beanfabrics.Path("this.files"));
                bnTable.setColumns(new BnColumn[] { 
                        new BnColumn(new Path("this.name"), "Name", 100, false),
                        new BnColumn(new Path("this.type"), "Type", 80, true) ,
                        new BnColumn(new Path("this.size"), "Size", 80, true) 
                });
                bnTable.addMouseListener(getEnterDirectoryAction());
            }
            return bnTable;
        }

        private BnMouseClickAction getEnterDirectoryAction() {
            if ( enterDirectoryAction == null) {
                enterDirectoryAction = new BnMouseClickAction();
                enterDirectoryAction.setModelProvider(getLocalModelProvider());
                enterDirectoryAction.setPath( new Path("enterSelectedDirectory"));
            }
            return enterDirectoryAction;
        }
    }

    
}


```
