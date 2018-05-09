```java

package wiki.snippets;

import java.awt.BorderLayout;
import java.awt.EventQueue;

import javax.swing.JFrame;
import javax.swing.JPanel;
import javax.swing.JScrollPane;

import org.beanfabrics.ModelProvider;
import org.beanfabrics.View;
import org.beanfabrics.model.AbstractPM;
import org.beanfabrics.model.ConversionException;
import org.beanfabrics.model.IntegerPM;
import org.beanfabrics.model.ListPM;
import org.beanfabrics.model.TextPM;
import org.beanfabrics.model.PMManager;
import org.beanfabrics.support.Validation;
import org.beanfabrics.swing.table.BnTable;
import org.beanfabrics.validation.ValidationRule;
import org.beanfabrics.validation.ValidationState;
/**
 * This sample demonstrates context dependent validation on list elements.
 * 
 * We have a list of articles for a journal. Each article has a title, a page length and a page number.
 * A page number is valid if it is not empty, not 0, and if the gap to the previous
 * article is 0.
 * 
 */
public class Sample012 {
    
    private static class ArticlePM extends AbstractPM {
        TextPM title = new TextPM();
        IntegerPM page = new IntegerPM();
        IntegerPM length = new IntegerPM();
        
        public ArticlePM() {
            PMManager.setup(this);
            page.setMandatory(true);
            length.setMandatory(true);
        }
        @Validation(path="page",message="page must be > 0")
        boolean isPositivePage() {
            return page.getInteger()>0;
        }
        @Validation(path="length",message="length must be > 0")
        boolean isPositiveLength() {
            return length.getInteger()>0;
        }
        public Integer getPage() {
            try {
                Integer result = page.getInteger();
                return result;
            } catch (ConversionException e) {
                // not an integer. ignore
                return null;
            }
        }
        public Integer getLength() {
            try {
                Integer result = length.getInteger();
                return result;
            } catch (ConversionException e) {
                // not an integer. ignore
                return null;
            }
        }

    }
    
    private static class JournalPM extends ListPM<ArticlePM> {
        
        public JournalPM() {
            PMManager.setup(this);
            // we have to enable revalidation on this list's elements
            // when one or more elements have changed. Since this slows
            // down the performance it is disabled by default - but we 
            // need it here.
            this.setRevalidateElementsOnChangeEnabled(true);
        }
        
        /**
         * Adds a new article with the specified title and length to this journal.
         * @param title
         * @param length
         */
        public void addArticle( String title, int length ) {
            final ArticlePM newArticle = new ArticlePM();
            newArticle.title.setText(title);
            newArticle.length.setInteger(length);
            newArticle.page.getValidator().add( new ValidationRule() {
                public ValidationState validate() {
                    return validateArticlePage(newArticle);
                }
            });
            this.add( newArticle);
        }
        
        private ValidationState validateArticlePage( ArticlePM article) {
            int page = article.getPage();
            ArticlePM previousArticle = findPreviousArticle(article);
            if ( previousArticle != null ) {
                int previousPage = previousArticle.getPage();
                Integer previousLength = previousArticle.getLength();
                if ( previousLength != null && previousPage + previousLength != page) {
                    return new ValidationState("This article's page is invalid");
                } 
            } 
            return null;
        }
        
        private ArticlePM findPreviousArticle( ArticlePM article) {
            Integer page = article.getPage();
            if ( page == null) {
                return null;
            }
            ArticlePM result = null;
            int previousPage = -1;
            for( ArticlePM other: this) {
                if ( other == article) {
                    continue;
                }
                Integer otherPage = other.getPage();
                if ( otherPage != null && otherPage <= page && otherPage > previousPage) {
                    previousPage = otherPage;
                    result = other;
                }
            }
            return result;
        }
        
    }
    
    private static class ChapterPanel extends JPanel implements View<JournalPM> {
        
        private BnTable bnTable;
        private JScrollPane scrollPane;
        private ModelProvider localModelProvider;
        
        public ChapterPanel() {
            setLayout(new BorderLayout());
            add(getScrollPane(), BorderLayout.CENTER);
        }
        
        public JournalPM getPresentationModel() {
            return getLocalModelProvider().getPresentationModel();
        }

        public void setPresentationModel(JournalPM pModel) {
            getLocalModelProvider().setPresentationModel(pModel);
        }
        
        private ModelProvider getLocalModelProvider() {
            if (localModelProvider == null) {
                localModelProvider = new ModelProvider(); // @wb:location=42,439
                localModelProvider.setPresentationModelType(JournalPM.class);
            }
            return localModelProvider;
        }
        private JScrollPane getScrollPane() {
            if (scrollPane == null) {
                scrollPane = new JScrollPane();
                scrollPane.setViewportView(getBnTable());
            }
            return scrollPane;
        }
        private BnTable getBnTable() {
            if (bnTable == null) {
                bnTable = new BnTable();
                bnTable.setPath(new org.beanfabrics.Path("this"));
                bnTable.setColumns(new org.beanfabrics.swing.table.BnColumn[] {
           new org.beanfabrics.swing.table.BnColumn( new org.beanfabrics.Path("this.page"), "Page", 70, true    )
           , new org.beanfabrics.swing.table.BnColumn( new org.beanfabrics.Path("this.title"), "Title", 100, false    )
           , new org.beanfabrics.swing.table.BnColumn( new org.beanfabrics.Path("this.length"), "Length", 70, false    )
           });
                bnTable.setModelProvider(getLocalModelProvider());
            }
            return bnTable;
        }
        
    }
    
    
    public static void main(String[] args) {
        final JournalPM model = new JournalPM();
        populate(model);
        EventQueue.invokeLater( new Runnable() {
        
            public void run() {
                ChapterPanel panel = new ChapterPanel();
                panel.setPresentationModel(model);
                
                JFrame frame = new JFrame();
                frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
                frame.add( panel);
                frame.setSize(400, 300);
                frame.setLocationRelativeTo(null);
                frame.setVisible(true);
            }
        });
        
    }
    
    private static void populate( JournalPM list) {
        String[] titles = new String[] {"design","implement","test","deploy","maintain"};
        for( String title: titles) {
            list.addArticle(title, 1);
        }
    }
}


```
