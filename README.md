
from flask import Flask, request, render_template_string, redirect, session
import sqlite3

app = Flask(__name__)
app.secret_key = "creative_studio_cle_secrete"

ADMIN_PASSWORD = "1234"
DATABASE = "demandes.db"


def connexion():
    return sqlite3.connect(DATABASE)


def initialiser():
    db = connexion()
    db.execute("""
        CREATE TABLE IF NOT EXISTS demandes (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            nom TEXT NOT NULL,
            contact TEXT NOT NULL,
            categorie TEXT NOT NULL,
            description TEXT NOT NULL
        )
    """)
    db.commit()
    db.close()


HTML = """
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Creative Studio</title>

<style>
* { box-sizing: border-box; }

body {
    background: #10101b;
    color: white;
    font-family: Arial, sans-serif;
    margin: 0;
}

header {
    text-align: center;
    padding: 30px 15px;
    background: #19192b;
}

h1 { color: #b18cff; }

main {
    max-width: 500px;
    margin: 30px auto;
    padding: 15px;
}

.card {
    background: #202037;
    padding: 25px;
    border-radius: 15px;
}

input, textarea, select {
    width: 100%;
    padding: 13px;
    margin: 9px 0;
    background: #111120;
    color: white;
    border: 1px solid #555;
    border-radius: 8px;
}

button {
    width: 100%;
    padding: 14px;
    background: #9565ed;
    color: white;
    border: none;
    border-radius: 8px;
    font-size: 16px;
}

p { color: #ccc; }
</style>
</head>

<body>

<header>
<h1>✦ CREATIVE STUDIO ✦</h1>
<p>Donne vie à tes idées !</p>
</header>

<main>
<div class="card">

<h2>Faire une demande</h2>

{% if success %}
<p style="color:#75e6a0">
✓ Ta demande a été envoyée avec succès !
</p>
{% endif %}

<form action="/envoyer" method="POST">

<input name="nom"
placeholder="Ton nom"
maxlength="80" required>

<input name="contact"
placeholder="Ton contact WhatsApp"
maxlength="100" required>

<select name="categorie" required>
<option value="">Choisir une création</option>
<option value="Image">Image personnalisée</option>
<option value="Sticker">Stickers</option>
<option value="Logo">Logo</option>
<option value="Montage">Montage photo</option>
<option value="Autre">Autre demande</option>
</select>

<textarea name="description"
placeholder="Décris ta demande..."
maxlength="2000"
rows="6" required></textarea>

<button type="submit">
Envoyer ma demande
</button>

</form>
</div>
</main>

</body>
</html>
"""


ADMIN = """
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Administration</title>
<style>
body {
    background:#10101b;
    color:white;
    font-family:Arial;
    padding:15px;
}
.card {
    background:#202037;
    padding:15px;
    margin:15px 0;
    border-radius:12px;
}
input,button {
    padding:12px;
    margin:5px;
}
</style>
</head>
<body>

<h1>Administration</h1>

{% if not logged %}
<form method="POST">
<input type="password"
name="password"
placeholder="Mot de passe"
required>
<button type="submit">Connexion</button>
</form>

{% else %}

<a href="/deconnexion" style="color:#b18cff">
Déconnexion
</a>

<h2>Demandes reçues</h2>

{% for d in demandes %}
<div class="card">
<h3>Demande #{{d[0]}}</h3>
<p>Nom : {{d[1]}}</p>
<p>Contact : {{d[2]}}</p>
<p>Type : {{d[3]}}</p>
<p>Description : {{d[4]}}</p>
</div>
{% else %}
<p>Aucune demande reçue.</p>
{% endfor %}

{% endif %}
</body>
</html>
"""


@app.route("/")
def accueil():
    return render_template_string(HTML, success=False)


@app.route("/envoyer", methods=["POST"])
def envoyer():

    nom = request.form.get("nom", "").strip()
    contact = request.form.get("contact", "").strip()
    categorie = request.form.get("categorie", "")
    description = request.form.get("description", "").strip()

    categories = ["Image", "Sticker", "Logo", "Montage", "Autre"]

    if not all([nom, contact, description]):
        return "Tous les champs sont obligatoires.", 400

    if categorie not in categories:
        return "Catégorie invalide.", 400

    db = connexion()

    db.execute("""
        INSERT INTO demandes
        (nom, contact, categorie, description)
        VALUES (?, ?, ?, ?)
    """, (nom, contact, categorie, description))

    db.commit()
    db.close()

    return render_template_string(HTML, success=True)


@app.route("/admin", methods=["GET", "POST"])
def administration():

    if request.method == "POST":
        if request.form.get("password") == ADMIN_PASSWORD:
            session["admin"] = True

    logged = session.get("admin", False)
    demandes = []

    if logged:
        db = connexion()
        demandes = db.execute(
            "SELECT * FROM demandes ORDER BY id DESC"
        ).fetchall()
        db.close()

    return render_template_string(
        ADMIN,
        logged=logged,
        demandes=demandes
    )


@app.route("/deconnexion")
def deconnexion():
    session.pop("admin", None)
    return redirect("/admin")


if __name__ == "__main__":
    initialiser()
    app.run(
        host="0.0.0.0",
        port=8080,
        debug=False
    )
<a class="btn" href="https://wa.me/50933757883" target="_blank">
  Me contacter sur WhatsApp
</a>

