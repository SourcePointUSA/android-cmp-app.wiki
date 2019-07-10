# Message Set up
In this guide we assume you've your message already setup on Sourcepoint's portal.
![Image Setup](https://github.com/SourcePointUSA/android-cmp-app/blob/master/wiki/img/message_setup.png)
The steps are similar for both bottom or top messages.

# Rendering the webview

There are two ways to "render" the `ConsentLib.webView` into your app. 
1. **By calling `ConsentLibBuilder.setViewGroup(ViewGroup)`**: This will signal to the ConsentLib that you want to leave the webview rendering up to us, so we'll render when the message is ready to be displayed and removed when the user has done interacting with the consent message.
2. **By managing the webview manually**: Simply don't call `ConsentLibBuilder.setViewGroup(ViewGroup)` when building the consentlib. This will signal to the ConsentLib that you want to manage the WebView yourself, so it will be up to you to render the webview when the message is ready and also to destroy it once everything is done. 

For our guide, we'll manage the WebView manually. We need to:
1. show the webview and resize to the bottom once the message is ready
2. if the user clicks on "show options" we need to resize the webview to take the fullscreen so we can show the privacy manager properly
3. remove the webview when it's no longer needed (`onInteractionComplete` or when the activity is pausing)

![Workflow](https://github.com/SourcePointUSA/android-cmp-app/blob/master/wiki/img/android_workflow.png)
Which translates into:
```java
ConsentLib.newBuilder(22, "mobile.demo", this)
    .setOnMessageReady(c -> {
        if(c.willShowMessage)
            showWebViewOnBottom(c.webView);
    })
    .setOnMessageChoiceSelect(c -> {
        if(c.choiceType == ConsentLib.MESSAGE_OPTIONS.SHOW_PRIVACY_MANAGER)
            resizeWebViewFullscreen(c.webView);
    })
    .setOnInteractionComplete(c -> {
        // Get the consents data here
        destroyConsentLib();
    })
    .build();
```

You may have noticed that there's a bit of code missing. Namely, `showWebViewOnBottom`, `resizeWebViewFullscreen` and `destroyConsentLib`. 
These will likely to be different for your own app where all you have to do is, resize the webview to show on the bottom of your screen, resize it to fullscreen and remove it from your view hierarchy. Here's an example on how you could do that (considering your app is using `ConstraintLayout`):

```java
private void showWebViewOnBottom(WebView webview) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN_MR1) {
        webview.setId(View.generateViewId());
    }
    webview.setBackgroundColor(Color.TRANSPARENT);
    ConstraintLayout layout = findViewById(R.id.main_view);
    layout.addView(webview);
    ConstraintSet constraintSet = new ConstraintSet();
    constraintSet.clone(layout);
    constraintSet.setElevation(webview.getId(), 10);
    constraintSet.connect(webview.getId(), ConstraintSet.BOTTOM, layout.getId(), ConstraintSet.BOTTOM, 0);
    constraintSet.connect(webview.getId(), ConstraintSet.LEFT, layout.getId(), ConstraintSet.LEFT, 0);
    constraintSet.constrainHeight(webview.getId(), 550);
    constraintSet.applyTo(layout);
}

private void resizeWebViewFullscreen(WebView webView) {
    ConstraintLayout layout = findViewById(R.id.main_view);
    ConstraintSet constraintSet = new ConstraintSet();
    constraintSet.setElevation(webView.getId(), 10);
    constraintSet.constrainWidth(webView.getId(), ConstraintLayout.LayoutParams.MATCH_PARENT);
    constraintSet.constrainHeight(webView.getId(), ConstraintLayout.LayoutParams.MATCH_PARENT);
    constraintSet.applyTo(layout);
}

private void destroyConsentLib() {
    if(consentLib != null) {
        if(consentLib.webView != null) {
            ConstraintLayout layout = findViewById(R.id.main_view);
            layout.removeView(consentLib.webView);
        }
        consentLib.destroy();
    }
}
```

# All together

And finally, putting everything together inside the Activity's lifecycle methods:

```java
public class MainActivity extends AppCompatActivity {

    private ConsentLib consentLib;

    private void showWebViewOnBottom(WebView webview) {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.JELLY_BEAN_MR1) {
            webview.setId(View.generateViewId());
        }
        webview.setBackgroundColor(Color.TRANSPARENT);
        ConstraintLayout layout = findViewById(R.id.main_view);
        layout.addView(webview);
        ConstraintSet constraintSet = new ConstraintSet();
        constraintSet.clone(layout);
        constraintSet.setElevation(webview.getId(), 10);
        constraintSet.connect(webview.getId(), ConstraintSet.BOTTOM, layout.getId(), ConstraintSet.BOTTOM, 0);
        constraintSet.connect(webview.getId(), ConstraintSet.LEFT, layout.getId(), ConstraintSet.LEFT, 0);
        constraintSet.constrainHeight(webview.getId(), 550);
        constraintSet.applyTo(layout);
    }

    private void resizeWebViewFullscreen(WebView webView) {
        ConstraintLayout layout = findViewById(R.id.main_view);
        ConstraintSet constraintSet = new ConstraintSet();
        constraintSet.setElevation(webView.getId(), 10);
        constraintSet.constrainWidth(webView.getId(), ConstraintLayout.LayoutParams.MATCH_PARENT);
        constraintSet.constrainHeight(webView.getId(), ConstraintLayout.LayoutParams.MATCH_PARENT);
        constraintSet.applyTo(layout);
    }

    private void destroyConsentLib() {
        if(consentLib != null) {
            if(consentLib.webView != null) {
                ConstraintLayout layout = findViewById(R.id.main_view);
                layout.removeView(consentLib.webView);
            }
            consentLib.destroy();
        }
    }

    private ConsentLib buildAndRunConsentLib() throws ConsentLibException {
        ConsentLib.newBuilder(22, "mobile.demo", this)
            .setTargetingParam("messageType", "bottom") // this is optional for our scenario
            .setOnMessageReady(c -> {
                if(c.willShowMessage)
                    showWebViewOnBottom(c.webView);
            })
            .setOnMessageChoiceSelect(c -> {
                if(c.choiceType == ConsentLib.MESSAGE_OPTIONS.SHOW_PRIVACY_MANAGER)
                    resizeWebViewFullscreen(c.webView);
            })
            .setOnInteractionComplete(c -> {
                // Get the consents data here
                destroyConsentLib();
            })
            .setOnErrorOccurred(c -> destroyConsentLib())
            .build();
    }

    @Override
    protected void onResume() {
        super.onResume();
        try {
            consentLib = buildAndRunConsentLib();
            consentLib.run();
        } catch (ConsentLibException e) {
            e.printStackTrace();
        }
    }

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }

    @Override
    protected void onPause() {
        super.onPause();
        destroyConsentLib();
    }
}
```
