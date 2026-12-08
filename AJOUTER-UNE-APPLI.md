# Ajouter une appli sur la page d'accueil

Page d'accueil : https://jyeff.github.io/

1. Sur GitHub, ouvrez le dépôt **Jyeff.github.io**, cliquez sur **index.html**, puis sur le crayon ✏️ (« Edit this file »).
2. Repérez le bloc qui commence par `<a class="appli"` et se termine par `</a>` (celui de JouBank Suisse).
3. Copiez ce bloc en entier et collez-le juste en dessous, avant la ligne `<!-- ===== FIN DES APPLIS ===== -->`.
4. Dans la copie, changez :
   - `href="..."` : l'adresse de la nouvelle appli ;
   - `--couleur` et `--pastel` : la couleur du bord et du rond (ex. `#1e88e5` et `#e3f2fd` pour du bleu) ;
   - l'image dans `<span class="icone">` : soit un emoji (ex. 🔢, 📖, 🕒) à la place de la balise `<img …>`, soit une image déposée dans le dossier `images` du dépôt (`<img src="images/nom.png" alt="">`) ;
   - le nom dans `<span class="nom">` ;
   - la petite phrase dans `<span class="quoi">`.
5. Cliquez sur **Commit changes…** puis encore sur **Commit changes**.
6. Attendez une ou deux minutes, puis rechargez https://jyeff.github.io/.

Exemple de bloc pour une nouvelle appli :

```html
<a class="appli" href="https://jyeff.github.io/nom-de-l-appli/" style="--couleur:#1e88e5; --pastel:#e3f2fd;">
  <span class="icone" aria-hidden="true">🔢</span>
  <span class="nom">Nom de l'appli</span>
  <span class="quoi">Ce qu'on y fait, en une phrase</span>
</a>
```
