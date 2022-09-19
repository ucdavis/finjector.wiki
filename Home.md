Welcome to the finjector wiki!

## New project setup

Detailing the steps to create a brand new .net6 react w/ typescript SPA, authenticated via CAS/OIDC.

We'd like to use the SpaProxy approach from the template, but with custom, simplified auth.  And we'll start the CRA template from scratch, instead of what's defaulted, for simplicity and to get the most up-to-date code.

## 1. Create the project structure

From the root of your project:

```
dotnet new react -n Finjector.Web
dotnet new sln
dotnet sln add Finjector.Web/Finjector.Web.csproj
```

## 2. Brand new CRA

The default template comes with old versions of react, router, and has plenty of stuff we don't want.  So let's dump it and create our own.

`rm -rf ClientApp`

and then create a new typescript based client app:

`npx create-react-app finjector-client --template typescript`

and then rename the resulting directory to `ClientApp` just to make everything easy.

## 3. Proxying and HTTP

New we have a new CRA server that'll run on port 3000.  We want (a) to have it run w/ a dev SSL cert, and most importantly (b) proxy non-client routes to our backend.  To do this, we'll need to adjust a few ports and introduce back in a few helper files we deleted previously.

We need to copy [aspnetcore-react.js](https://github.com/dotnet/spa-templates/blob/main/src/content/React-CSharp/ClientApp/aspnetcore-react.js), [aspnetcore-https.js](https://github.com/dotnet/spa-templates/blob/main/src/content/React-CSharp/ClientApp/aspnetcore-https.js), and [src/setupProxy.js](https://github.com/dotnet/spa-templates/blob/main/src/content/React-CSharp/ClientApp/src/setupProxy.js) from the dotnet spa-templates repo.  In the setupProxy file, remove the #if section.

We also want the [.env.development](https://github.com/dotnet/spa-templates/blob/main/src/content/React-CSharp/ClientApp/.env.development) and [.env](https://github.com/dotnet/spa-templates/blob/main/src/content/React-CSharp/ClientApp/.env) files.

For `.env.development` just use these values:

```
PORT=3000
HTTPS=true
```

We'll also need to install the `http-proxy-middleware` npm package since setupProxy uses that.  See the package.json in the templates repo for the proper version.

Now, in your `package.json` file, add the following to the `scripts` section:

```
 "prestart": "node aspnetcore-https && node aspnetcore-react",
```

## 4. Ports

We want it to appear we are always using our client address, `https://localhost:3000`.  Anything not intended for our client (hopefully just API routes and auth) will go through the proxy and be transparently delivered to our .net backend.

So first, find your `*.csproj` file and ensure it has

`<SpaProxyServerUrl>https://localhost:3000</SpaProxyServerUrl>`