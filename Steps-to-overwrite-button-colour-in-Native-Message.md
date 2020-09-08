## # To customise style of button , textview, or text from native message , follow the below process
1. Override the  setAttributes(NativeMessageAttrs attrs) method
1. Get the element for which style has to be modified "getAcceptAll()"
1. Set the desired attribute  i.e.  getAcceptAll().button.setBackgroundColor(Color.GRAY);

Below is complete code snippet


 `@Override`
 `public void setAttributes(NativeMessageAttrs attrs){`
    
   `super.setAttributes(attrs);`
    
   `//Here one can extend this method in order to set customized attributes other then the ones`

   `//already set in the super.setAttributes. No need to completely override this method.`
    
   `getAcceptAll().button.setBackgroundColor(Color.GRAY);`

   `}`