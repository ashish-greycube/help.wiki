### A. Using Doppio:

```
bench get-app https://github.com/NagariaHussain/doppio
```

ref: https://github.com/NagariaHussain/doppio?tab=readme-ov-file#doppio

#### 1. Create Custom new-app:

```
bench new-app <your_app_name>
```

#### 2. Add frappe-ui:

```
bench add-frappe-ui
```

<img src="https://github.com/user-attachments/assets/6f63db30-b64d-4042-b50c-60bee70fa23b" width=90% heigth=auto>



#### 3. create desk page (optional):

```
bench --site <site-name> add-desk-page --app <your_app_name>
```
<hr>

go to - cd apps/<your_app_name>/<frontend>

#### 4. Update Vue to the latest

```
yarn add vue@latest 
```

#### 5. Update Tailwind and its peers
```
yarn add -D tailwindcss@latest postcss@latest autoprefixer@latest
```

#### 6. Update FrappeUI
```
npm install frappe-ui@latest
```

#### 7. Add Require Dependencies

| Package | Description | Installation Command |
|---------|-------------|----------------------|
| [vuedraggable](https://www.npmjs.com/package/vuedraggable) | Allowing drag-and-drop and synchronization with view model array | `npm i vuedraggable` |
| [Pinia](https://pinia.vuejs.org/getting-started.html) | Store library for Vue to share state across components/pages | `npm install pinia` |
| [dayjs](https://www.npmjs.com/package/dayjs?activeTab=readme) | Displays dates and times for modern browsers | `npm i dayjs` |
| [lucide-vue-next](https://lucide.dev/guide/vue/) | Vue icon components | `npm install lucide-vue-next` |
| [plyr](https://www.npmjs.com/package/plyr) | Media player that supports modern browsers | `npm i plyr` |
| [vue-chartjs](https://www.npmjs.com/package/vue-chartjs) | Easily create reusable chart components | `npm i vue-chartjs` |
| [vue3-apexcharts](https://www.npmjs.com/package/vue3-apexcharts) | Build interactive visualizations in Vue | `npm i vue3-apexcharts` |
| [VuePDF](https://www.npmjs.com/package/@tato30/vue-pdf) | Flexibly Render PDF Pages Within vue | `npm i @tato30/vue-pdf` |

#### 7. build

```
npm run dev
npm run build
```

or 

```
"dev": "cd <your-vue-app-folder> && yarn dev",
"build": "cd <your-vue-app-folder> && yarn build"
```



<hr>

#### B. Manual Steps:

#### 1. In Bench Folder Create new vue app:

   Ref: https://youtu.be/RV-FuSr3TJ8?list=PLQGFK8RiEPSII8N7iwhjqrPTQXq1T42Jl&t=3534

```
npm create vue@latest
```
```
cd vue-app-name/
```
```
npm install
```

#### 2. Install Tailwind CSS in vue-app:

   Ref: https://tailwindcss.com/docs/guides/vite#vue

   cd vue-app-name/

```
npm install -D tailwindcss postcss autoprefixer
```
```
npx tailwindcss init -p
```
   Integrating tailwindcss into vue-app:

   https://youtu.be/XKY_ypnsNfE?list=PLQGFK8RiEPSII8N7iwhjqrPTQXq1T42Jl&t=4477 

#### 3. Install frappe-ui in vue-app:

```
npm install frappe-ui 
```
Add Frappe-UI into vue-app

https://youtu.be/Ik-Y6zN3Bkw?list=PLQGFK8RiEPSII8N7iwhjqrPTQXq1T42Jl&t=635

github ref: 

https://github.com/frappe/builder/blob/develop/frontend/vite.config.mj

https://github.com/frappe/builder/blob/develop/frontend/tailwind.config.js

#### 4. Add vue-app into Frappe Custom App

create new custom app
```
bench new-app app-name
```
install-app in site
```
bench --site site-name install-app app-name
```
Connect Vue-app with frappe custom-app:
Ref- https://youtu.be/Ik-Y6zN3Bkw?list=PLQGFK8RiEPSII8N7iwhjqrPTQXq1T42Jl&t=2294







