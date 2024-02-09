### Assets Bundling in Page(for desk):
1. Build New Page from page doctype and make it *standard*.

   This will create 2 files in:
   > go to vscode ->app ->app ->module ->page ->page-name ->[.js, .json]

2. In terminal install any external javascript library in your app using yarn.

   > yarn add js-confetti

   <img src="https://github.com/ashish-greycube/help/assets/155966160/43e54710-6977-40a5-9339-2da83a85c633" alt="image" width="600">

   - After Installtion js library will add in:
         - app's package.json file and node_module folder

3. Build and start Bench

   > bench build --app library_management

   > bench start

4. Create Bundle file in:
   > app -> public -> js(e.g.library.bundle.js)

5. Import js-confetti library in *bundle.js* file
   - after importing 2 .js files are added in 

     > app -> public -> dist -> js(folder)

6. In page's .js file add bundle.js file:
   > frappe.require(['library.bundle.js'() =>{}])

Now, You can show the impact or styling of bundle.js file in your desk(page)!!



