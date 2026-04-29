# TP 1 : Exploration avec les DevTools

## Objectifs

- Analyser les requêtes/réponses HTTP
- Comprendre les headers
- Observer les codes de statut

---

## 1.1 Ouvrir les DevTools

- Ouvrez Chrome ou Firefox
- Appuyez sur F12 ou Ctrl+Shift+I
- Allez dans l'onglet Network (Réseau)

---

## 1.2 Observer une requête simple

- Cochez "Preserve log" pour garder l'historique
- Naviguez vers https://httpbin.org/get
- Cliquez sur la requête dans la liste

---

## Questions et réponses

### 1. Quel est le code de statut ?

👉 Le code de statut est : **200 OK**  
 Cela signifie que la requête a réussi et que le serveur a répondu correctement.

---

### 2. Quels headers de requête sont envoyés ?

:authority
www.bing.com
:method
POST
:path
/web/xlsc.aspx?dl=1&f=8
:scheme
https
accept
_/_
accept-encoding
gzip, deflate, br, zstd
accept-language
fr-FR,fr;q=0.9,en-US;q=0.8,en;q=0.7
content-length
828
content-type
text/xml
cookie

---

### 3. Quel est le Content-Type de la réponse ?

application/json

## 1.3 Tester différentes méthodes

### GET

{args: {…}, headers: {…}, origin: '196.115.173.16', url: 'https://httpbin.org/get'}
args
:
{}
headers
:
{Accept: '_/_', Accept-Encoding: 'gzip, deflate, br, zstd', Accept-Language: 'en-US,en;q=0.9,ar-MA;q=0.8,ar;q=0.7,fr-FR;q=0.6,fr;q=0.5', Host: 'httpbin.org', Priority: 'u=1, i', …}
origin
:
"196.115.173.16"
url
:
"https://httpbin.org/get"
[[Prototype]]
:
Object

### POST

fetch('https://httpbin.org/post', {method: 'POST', headers: { 'Content-Type': 'pplication/json'} ,body: JSON.stringify({name: 'John', age:30})}).then(r => r.json()).then(console.log);
Promise {<pending>}
{args: {…}, data: '{"name":"John","age":30}', files: {…}, form: {…}, headers: {…}, …}
args
:
{}
data
:
"{\"name\":\"John\",\"age\":30}"
files
:
{}
form
:
{}
headers
:
{Accept: '_/_', Accept-Encoding: 'gzip, deflate, br, zstd', Accept-Language: 'en-US,en;q=0.9,ar-MA;q=0.8,ar;q=0.7,fr-FR;q=0.6,fr;q=0.5', Content-Length: '24', Content-Type: 'pplication/json', …}
json
:
{age: 30, name: 'John'}
origin
:
"196.115.173.16"
url
:
"https://httpbin.org/post"
[[Prototype]]
:
Object

## 1.4 Observation des codes de statut HTTP

Voici les résultats observés après avoir testé les différentes URLs sur `httpbin.org` via l'onglet **Network** des outils de développement :

| URL          | Code Status                   | Catégorie      | Description                                                         |
| :----------- | :---------------------------- | :------------- | :------------------------------------------------------------------ |
| `status/200` | **200 OK**                    | Succès         | La requête a réussi et le serveur a renvoyé la ressource.           |
| `status/404` | **404 Not Found**             | Erreur Client  | La ressource demandée n'existe pas ou l'URL est incorrecte.         |
| `status/500` | **500 Internal Server Error** | Erreur Serveur | Le serveur a rencontré un problème interne et ne peut pas répondre. |
| `redirect/3` | **302 Found**                 | Redirection    | Le serveur redirige le client vers une autre URL                    |

# exercice

| URL                      | Méthode | Code | Content-Type              |
| :----------------------- | :------ | :--- | :------------------------ |
| `httpbin.org/get`        | GET     | 200  | application/json          |
| `httpbin.org/post`       | POST    | 200  | application/json          |
| `httpbin.org/status/201` | GET     | 201  | text/plain; charset=utf-8 |

# TP 2 : Maîtrise de cURL

## 2.1 Question : Quelle est la différence entre -i et -v ?

- **-i** : affiche uniquement les headers de la réponse HTTP (status + headers + body)
- **-v** : mode verbose, affiche les détails complets de la requête et de la réponse (DNS, handshake, headers envoyés + reçus)

## 2.2 Requête POST avec données

# Form data

{
"args": {},
"data": "{\"name\":\"John\",\"email\":\"john@example.com\"}",
"files": {},
"form": {},
"headers": {
"Accept": "_/_",
"Content-Length": "42",
"Content-Type": "application/json",
"Host": "httpbin.org",
"User-Agent": "curl/8.9.1",
"X-Amzn-Trace-Id": "Root=1-69f10f88-3286c4c038e224b855a2632c"
},
"json": {
"email": "john@example.com",
"name": "John"
},
"origin": "196.115.173.16",
"url": "https://httpbin.org/post"
}

# 2.3 Headers personnalisés

{
"args": {},
"data": "{\"name\":\"John\",\"email\":\"john@example.com\"}",
"files": {},
"form": {},
"headers": {
"Accept": "_/_",
"Content-Length": "42",
"Content-Type": "application/json",
"Host": "httpbin.org",
"User-Agent": "curl/8.9.1",
"X-Amzn-Trace-Id": "Root=1-69f10fad-5fc3ef6e3e9194fa3491eff0"
},
"json": {
"email": "john@example.com",
"name": "John"
},
"origin": "196.115.173.16",
"url": "https://httpbin.org/post"
}

# 2.4 Suivre les redirections

# Sans -L (s'arrête à la redirection)

{
"args": {},
"data": "{\"name\":\"John\",\"email\":\"john@example.com\"}",
"files": {},
"form": {},
"headers": {
"Accept": "_/_",
"Content-Length": "42",
"Content-Type": "application/json",
"Host": "httpbin.org",
"User-Agent": "curl/8.9.1",
"X-Amzn-Trace-Id": "Root=1-69f10fad-5fc3ef6e3e9194fa3491eff0"
},
"json": {
"email": "john@example.com",
"name": "John"
},
"origin": "196.115.173.16",
"url": "https://httpbin.org/post"
}

# 2.5 Télécharger un fichier

{
"args": {},
"headers": {
"Accept": "_/_",
"Host": "httpbin.org",
"User-Agent": "curl/8.9.1",
"X-Amzn-Trace-Id": "Root=1-69f11058-53f4e69903855f8e05dfd7d1"
},
"origin": "196.115.173.16",
"url": "https://httpbin.org/get"
}

## Exercice avancé

curl.exe -i -X POST https://httpbin.org/post -H "Content-Type: application/json" -H "X-Custom-Header: MonHeader" -d "{\"action\":\"test\",\"value\":42}"

# TP 3 : API REST avec JavaScript

# 3.1 GET basique

(10) [{…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}, {…}]
0
:
{id: 1, name: 'Leanne Graham', username: 'Bret', email: 'Sincere@april.biz', address: {…}, …}
1
:
{id: 2, name: 'Ervin Howell', username: 'Antonette', email: 'Shanna@melissa.tv', address: {…}, …}
2
:
{id: 3, name: 'Clementine Bauch', username: 'Samantha', email: 'Nathan@yesenia.net', address: {…}, …}
3
:
{id: 4, name: 'Patricia Lebsack', username: 'Karianne', email: 'Julianne.OConner@kory.org', address: {…}, …}
4
:
{id: 5, name: 'Chelsey Dietrich', username: 'Kamren', email: 'Lucio_Hettinger@annie.ca', address: {…}, …}
5
:
{id: 6, name: 'Mrs. Dennis Schulist', username: 'Leopoldo_Corkery', email: 'Karley_Dach@jasper.info', address: {…}, …}
6
:
{id: 7, name: 'Kurtis Weissnat', username: 'Elwyn.Skiles', email: 'Telly.Hoeger@billy.biz', address: {…}, …}
7
:
{id: 8, name: 'Nicholas Runolfsdottir V', username: 'Maxime_Nienow', email: 'Sherwood@rosamond.me', address: {…}, …}
8
:
{id: 9, name: 'Glenna Reichert', username: 'Delphine', email: 'Chaim_McDermott@dana.io', address: {…}, …}
9
:
{id: 10, name: 'Clementina DuBuque', username: 'Moriah.Stanton', email: 'Rey.Padberg@karina.biz', address: {…}, …}
length
:
10
[[Prototype]]
:
Array(0)

# 3.2 POST - Créer une ressource

{title: 'Mon article', body: 'Contenu de Larticle', userId: 1, id: 101}
body
:
"Contenu de Larticle"
id
:
101
title
:
"Mon article"
userId
:
1
[[Prototype]]
:
Object

# 3.3 PUT - Modifier une ressource

{title: 'Article modifie', body: 'Nouveau contenu', userId: 1, id: 1}
body
:
"Nouveau contenu"
id
:
1
title
:
"Article modifie"
userId
:
1
[[Prototype]]
:
Object

# 3.4 DELETE - Supprimer une ressource

//
async function deletePost(id) { const response = await fetch(`https://jsonplaceholder.typicode.com/posts/${id}`,{ method: 'DELETE' }); return response.ok;} deletePost(1).then(result => console.log(result)).catch(console.error);
Promise {<pending>}
VM3505:1 true

# exercice pratique

async function fetchWithRetry(url, options = {}, maxRetries = 3) {
let attempt = 0;

while (attempt <= maxRetries) {
try {
const response = await fetch(url, options);

      // Si erreur serveur (5xx)
      if (response.status >= 500 && response.status < 600) {
        throw new Error(`Server error: ${response.status}`);
      }

      // Succès
      return response;

    } catch (error) {
      if (attempt === maxRetries) {
        throw error; // plus de tentatives
      }

      // attendre 1 seconde
      await new Promise(resolve => setTimeout(resolve, 1000));

      attempt++;
      console.log(`Retry ${attempt}...`);
    }

}
}
// exemple dutilisation
fetchWithRetry('https://httpbin.org/status/500', {}, 3)
.then(res => res.text())
.then(console.log)
.catch(err => console.error("Erreur finale :", err.message));

# TP 4: Analyse des Headers de Sécurité

# 4.1 Vérifier les headers d'un site

# Voir tous les headers

HTTP/1.1 301 Moved Permanently
Location: https://www.google.com/
Content-Type: text/html; charset=UTF-8
Content-Security-Policy-Report-Only: object-src 'none';base-uri 'self';script-src 'nonce-CKFSIUORbWtwy9jT8L5cQg' 'strict-dynamic' 'report-sample' 'unsafe-eval' 'unsafe-inline' https: http:;report-uri https://csp.withgoogle.com/csp/gws/other-hp
Date: Wed, 29 Apr 2026 19:30:10 GMT
Expires: Fri, 29 May 2026 19:30:10 GMT
Cache-Control: public, max-age=2592000
Server: gws
Content-Length: 220
X-XSS-Protection: 0
X-Frame-Options: SAMEORIGIN
Alt-Svc: h3=":443"; ma=2592000,h3-29=":443"; ma=2592000

# Headers importants à chercher

curl: option -o: requires parameter
curl: try 'curl --help' for more information

# 4.2 Analyser avec Security Headers

Security Report Summary
A
Site: https://github.com/
IP Address: 4.208.26.197
Report Time: 29 Apr 2026 19:33:34 UTC
Headers:
Strict-Transport-Security X-Frame-Options X-Content-Type-Options Referrer-Policy Content-Security-Policy

# exercice

Site HSTS X-Frame CSP Note
github.com ✔️ ✔️ ✔️ A
google.com ✔️ ✔️ ✔️ A
facebook.com ✔️ ✔️ ✔️ A

# TP 5 : Cache HTTP

## 🔹 Exercice 1 : Page HTML + Cache

### 📄 index.html

```html
<!DOCTYPE html>
<html>
  <head>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <h1>Test Cache</h1>
    <img src="image.jpg" />
    <script src="script.js"></script>
  </body>
</html>
```

## 🔹 Exercice 3 : Questions

### ❓ no-cache vs no-store

- **no-cache** : la ressource peut être stockée mais doit être revalidée auprès du serveur avant utilisation
- **no-store** : la ressource ne doit jamais être stockée (ni par le navigateur ni par les proxies)

---

### ❓ Pourquoi POST n’est pas idempotent ?

- Une requête est idempotente si plusieurs exécutions donnent le même résultat
- **POST** crée ou modifie des données → chaque requête peut produire un résultat différent

---

### ❓ Que se passe-t-il avec un code 301 ?

- **301 = redirection permanente**
- Le navigateur redirige automatiquement vers la nouvelle URL
- La redirection peut être mise en cache

---

### ❓ À quoi sert le header Origin ?

- Indique l’origine de la requête (domaine, protocole, port)
- Utilisé principalement pour la sécurité **CORS**

---

### ❓ Pourquoi utiliser HttpOnly ?

- Empêche l’accès aux cookies via JavaScript
- Protège les cookies de session contre les attaques **XSS**
