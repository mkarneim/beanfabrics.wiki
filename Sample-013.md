```java

package wiki.snippets;

import java.awt.EventQueue;
import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.File;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;

import javax.swing.JFileChooser;
import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.swing.JScrollPane;
import javax.swing.SpringLayout;
import javax.swing.border.EmptyBorder;

import org.beanfabrics.ModelProvider;
import org.beanfabrics.View;
import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.BooleanPM;
import org.beanfabrics.model.OperationPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.support.OnChange;
import org.beanfabrics.support.Operation;
import org.beanfabrics.support.Service;
import org.beanfabrics.support.Validation;
import org.beanfabrics.swing.BnButton;
import org.beanfabrics.swing.BnTextArea;
import org.beanfabrics.swing.BnTextField;

/**
 * Simple text editor
 */
public class Sample013 {
    /**
     * DirectoryViewer program
     */
    public static void main(String[] args) {
        // create the PresentationModel for the text editor
        final TextEditorPM model = new TextEditorPM();

        // run the GUI
        EventQueue.invokeLater( new Runnable() {
            public void run() {
                // create the view for the text editor
                TextEditorView panel = new TextEditorView();
                // assign the model to it
                panel.setPresentationModel(model);

                // place the view inside a frame an show it
                JFrame frame = new JFrame("Text Editor");
                frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
                frame.add(panel);
                frame.setSize(400,400);
                frame.setLocationRelativeTo(null);
                frame.setVisible(true);

                // provide a service object to enable the model to load and save text files
                model.getContext().addService(FileUtil.class, new FileUtil(frame));
            }
        });
    }

    /**
     * The TextEditorPM is the model for the TextEditorView.
     */
    static class TextEditorPM extends AbstractPM {
        OperationPM openFile = new OperationPM();
        OperationPM saveFile = new OperationPM();
        TextPM filename = new TextPM();
        TextPM content = new TextPM();
        BooleanPM modified = new BooleanPM();

        File file;
        FileUtil fileUtil;

        public TextEditorPM() {
            PMManager.setup(this);
            filename.setEditable(false);
            modified.setEditable(false);
        }

        @Service
        public void setFileUtil( FileUtil fileUtil) {
            this.fileUtil = fileUtil;
            this.revalidateProperties();
        }

        @OnChange(path="content")
        void updateModified() {
            modified.setBoolean( content.isModified());
        }
        @Operation
        void openFile() throws IOException {
            File dir = (file==null)?new File(System.getProperty("user.home")):file.getParentFile();
            File fileToOpen = fileUtil.chooseFileForOpen(dir);
            if ( fileToOpen != null) {
                String text = fileUtil.loadText(fileToOpen);
                content.setText(text);
                content.preset();
                file = fileToOpen;
                filename.setText(file.getAbsolutePath());
            }
        }
        @Operation
        void saveFile() throws IOException {
            File fileToSave = (file==null)?new File(System.getProperty("user.home")+File.separator+"untitled.txt"):file;
            fileToSave = fileUtil.chooseFileForSave(fileToSave);
            if ( fileToSave != null) {
                String text = content.getText();
                fileUtil.saveText( fileToSave, text);
                content.preset();
                file = fileToSave;
                filename.setText(file.getAbsolutePath());
            }
        }
        @Validation(path="saveFile",message="No changes")
        boolean isModified() {
            return modified.getBoolean();
        }
        @Validation(path={"saveFile","openFile"},message="No FileUtil-Service found")
        boolean hasFileUtil() {
            return fileUtil != null;
        }
    }


    /**
     * The TextEditorView is the view on the TextEditorPM. This class is created with a GUI builder.
     */
    @SuppressWarnings("serial")
    static class TextEditorView extends JPanel implements View<TextEditorPM> {
        private BnTextField bnTextField;
        private BnTextArea bnTextArea;
        private JScrollPane scrollPane;
        private BnButton saveBnButton;
        private BnButton openBnButton;
        private ModelProvider localModelProvider;

        public TextEditorView() {
            final SpringLayout springLayout = new SpringLayout();
            setLayout( springLayout);
            add(getOpenBnButton());
            springLayout.putConstraint(SpringLayout.EAST, getOpenBnButton(), 75, SpringLayout.WEST, this);
            springLayout.putConstraint(SpringLayout.SOUTH, getOpenBnButton(), 35, SpringLayout.NORTH, this);
            add(getSaveBnButton());
            springLayout.putConstraint(SpringLayout.SOUTH, getSaveBnButton(), 35, SpringLayout.NORTH, this);
            springLayout.putConstraint(SpringLayout.EAST, getSaveBnButton(), 155, SpringLayout.WEST, this);
            add(getScrollPane());
            springLayout.putConstraint(SpringLayout.EAST, getScrollPane(), -5, SpringLayout.EAST, this);
            springLayout.putConstraint(SpringLayout.WEST, getScrollPane(), 5, SpringLayout.WEST, this);
            add(getBnTextField());
            springLayout.putConstraint(SpringLayout.SOUTH, getScrollPane(), 0, SpringLayout.NORTH, getBnTextField());
            springLayout.putConstraint(SpringLayout.NORTH, getScrollPane(), 45, SpringLayout.NORTH, this);
            springLayout.putConstraint(SpringLayout.EAST, getBnTextField(), -5, SpringLayout.EAST, this);
            springLayout.putConstraint(SpringLayout.WEST, getBnTextField(), 5, SpringLayout.WEST, this);
            springLayout.putConstraint(SpringLayout.SOUTH, getBnTextField(), -5, SpringLayout.SOUTH, this);
            
        }

        public TextEditorPM getPresentationModel() {
            return getLocalModelProvider().getPresentationModel();
        }

        public void setPresentationModel(TextEditorPM pModel) {
            getLocalModelProvider().setPresentationModel(pModel);
        }

        private ModelProvider getLocalModelProvider() {
            if (localModelProvider == null) {
                localModelProvider = new ModelProvider(); // @wb:location=17,471
                localModelProvider.setPresentationModelType(TextEditorPM.class);
            }
            return localModelProvider;
        }

        private BnButton getOpenBnButton() {
            if (openBnButton == null) {
                openBnButton = new BnButton();
                openBnButton.setPath(new org.beanfabrics.Path("this.openFile"));
                openBnButton.setModelProvider(getLocalModelProvider());
                openBnButton.setText("Open");
            }
            return openBnButton;
        }

        private BnButton getSaveBnButton() {
            if (saveBnButton == null) {
                saveBnButton = new BnButton();
                saveBnButton.setPath(new org.beanfabrics.Path("this.saveFile"));
                saveBnButton.setModelProvider(getLocalModelProvider());
                saveBnButton.setText("Save");
            }
            return saveBnButton;
        }

        private JScrollPane getScrollPane() {
            if (scrollPane == null) {
                scrollPane = new JScrollPane();
                scrollPane.setViewportView(getBnTextArea());
            }
            return scrollPane;
        }

        private BnTextArea getBnTextArea() {
            if (bnTextArea == null) {
                bnTextArea = new BnTextArea();
                bnTextArea.setPath(new org.beanfabrics.Path("this.content"));
                bnTextArea.setModelProvider(getLocalModelProvider());
            }
            return bnTextArea;
        }

        private BnTextField getBnTextField() {
            if (bnTextField == null) {
                bnTextField = new BnTextField();
                bnTextField.setPath(new org.beanfabrics.Path("this.filename"));
                bnTextField.setModelProvider(getLocalModelProvider());
                bnTextField.setOpaque(false);
                bnTextField.setBorder(new EmptyBorder(0, 0, 0, 0));
            }
            return bnTextField;
        }
    }


    /**
     * Helper class for loading and saving text files.
     */
    static class FileUtil {
        JFrame parentFrame;

        public FileUtil( JFrame parent) {
            this.parentFrame = parent;
        }

        public File chooseFileForOpen(File dir) {
            JFileChooser chooser = new JFileChooser();
            chooser.setCurrentDirectory(dir);
            int returnVal = chooser.showOpenDialog(parentFrame);
            if (returnVal == JFileChooser.APPROVE_OPTION) {
                return chooser.getSelectedFile();
            } else {
                return null;
            }
        }

        public File chooseFileForSave(File file) {
            JFileChooser chooser = new JFileChooser();
            chooser.setSelectedFile(file);
            int returnVal = chooser.showSaveDialog(parentFrame);
            if (returnVal == JFileChooser.APPROVE_OPTION) {
                return chooser.getSelectedFile();
            } else {
                return null;
            }
        }

        public void saveText(File fileToSave, String text) throws IOException {
            BufferedWriter out = new BufferedWriter(new FileWriter(fileToSave));
            out.write( text);
            out.close();
        }

        public String loadText(File fileToOpen) throws IOException {
            StringBuffer buf = new StringBuffer();
            BufferedReader in = new BufferedReader(new FileReader(fileToOpen));
            String str;
            while ((str = in.readLine()) != null) {
                buf.append(str).append("\n");
            }
            in.close();
            return buf.toString();
        }
    }
}


```
