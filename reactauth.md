# First react example
This example will cover my first steps - later it should be used as a part of [keycloakTests](https://github.com/OkieOth/keycloakTests)

```bash
cd BASE_DIR_FOR_PROGS
create-react-app reactauth
cd reactauth/
# first start ...
# npm start
# project spezific installation of webpack
#npm install --save-dev webpack # not needed any longer is part of create-react-app

# prepare the program
vim public/index.html
```

```html
<!-- content of index.html -->
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="shortcut icon" href="%PUBLIC_URL%/favicon.ico">
    <title>React App</title>
  </head>
  <body>
    <div id="root"></div>
    <!-- new stuff -->
    <script src="dist/main.js"></script>
  </body>
</html>
```