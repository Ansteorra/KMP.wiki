The solution has all JavaScript and CSS built using Lavaral Mixins to manage Webpack compiles.

To develop JavaScript to your plugin add your JavaScript to the `app\plugins\YOUR_PLUGIN\Assets\js` subfolder. 

While the solution does not dictate how you choose to implement client side functionality in your plugin the platform has settled on using a mixture of vanilla JS, Hotwire [Turbo](https://turbo.hotwired.dev/) and [Stimulus](https://stimulus.hotwired.dev/).

Our approach is to place controllers in the `app\plugins\YOUR_PLUGIN\Assets\js\controllers` folder and let webpack pick them up during its build process. 

To do local development keep a terminal open in VS Code and run `npm run watch` in the `app\` folder. 

You can find a large number of prebuilt and reusable controllers (like a Kanban board and the autocomplete dropdown controllers) in `app\Assets\js\controllers` 

Be forwarned, KMP does not have jQuery included.. However it does have Bootstrap 5's javascript libraries available. 

