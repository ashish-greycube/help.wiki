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

   <img src="https://github.com/ashish-greycube/help/assets/155972304/0a3d6c5a-dac1-4ab0-886d-e31b562fee36" alt="image" width="600">

   - after importing js-confetti, 2 .js files are added in 

     > app -> public -> dist -> js(folder)

6. In page's .js file add bundle.js file:
   > frappe.require(['library.bundle.js'() =>{}])

Now, You can show the impact or styling of bundle.js file in your desk(page)!!



### Assets Bundling in Web :

- Installation steps for external js library are same as for page

1. Create new .html file in 

   > app -> www (e.g. library.html)

2. In .html file add template using jinja

   > {%- extends "templates/web.html" -%}

3. Add bundle.js file in .html file using jinja

   > {%- block script -%} <br>
   {{ include_script('library.bundle.js') }} <br>
   {%- endblock -%}

Now, You can show the impact or styling of bundle.js file in your web page !!

- If you want to give impact of bundle.js file in all web pages :

   Add bundle.js file in app's hooks.py file 

   > web_include_js = ['library.bundle.js']


