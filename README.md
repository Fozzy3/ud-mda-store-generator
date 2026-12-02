<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Store Generator: Model-driven landing pages from XML, XSD and XSLT"></p>

A prototype that generates simple web pages from a model, following the MDA and MDE approach. It was built in July 2024 by students of Advanced Software Trends (Tendencias Avanzadas de Software) at Universidad Distrital Francisco José de Caldas. The original README calls the output "stores"; the metamodel itself describes a blog-style landing page.

> **Status:** finished in 2024. Kept as an archive; not maintained.

## What it does

- Defines the page metamodel as an XML Schema: header with social links, navbar with logo and pages, main area with a featured post, a list of posts and a contact block, and a footer.
- **Form** page: you choose the parts of the page, the app builds the XML model in the browser with `xmlbuilder2` and sends it to the server.
- **Upload XML** page: you upload an XML model you wrote by hand and see whether it is valid.
- The FastAPI server validates the model against the XSD, transforms it to HTML with XSLT, and packs a `.zip` with `index.html`, CSS and icons. The form shows a download link for it.
- Validation errors from the schema come back to the user as a message.

```mermaid
flowchart LR
  F["React form or XML upload"] -- "POST /validate_xml" --> V["FastAPI: validate with XSD"]
  V --> T["Transform with XSLT"]
  T --> Z["ZIP: index.html + CSS + icons"]
  Z -- "GET /download/{name}" --> F
```

## Stack

| Part | Tools |
|---|---|
| Client | React 18 (Create React App), React Router, React Bootstrap, Axios, xmlbuilder2 |
| Server | Python, FastAPI, Hypercorn, lxml (XSD validation and XSLT) |

## Run it

Untested since 2024. Steps from the original README (Windows, Python 3.9 or newer).

```bash
# server, http://localhost:8000
cd server
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
hypercorn main:app --bind 0.0.0.0:8000

# client, http://localhost:3000
cd client
npm install
npm start
```

## Structure

```
client/                   React app
  src/components/         landing page, form, XML upload, navbar
  src/db/posts.js         sample posts offered in the form
  XML DE PRUEBA.XML       sample model
server/
  main.py                 FastAPI app: /validate_xml and /download
  resources/xsd0.1.xsd    metamodel used for validation
  resources/transform.xslt XML to HTML transformation
  resources/css, assets   styles and icons packed into the ZIP
  blog.xsd                another version of the metamodel
```

## Credits

Carlos Mora, Steven Espejo and diegobauto (names from the commit history).
