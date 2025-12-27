<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Université IRGIB Africa</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Segoe UI", Arial, sans-serif;
        }

        body {
            background-color: #f4f6f9;
            color: #333;
        }

        header {
            background: linear-gradient(135deg, #002f6c, #0056b3);
            color: white;
            padding: 60px 20px;
            text-align: center;
        }

        header h1 {
            font-size: 3em;
            margin-bottom: 15px;
        }

        header p {
            font-size: 1.2em;
        }

        nav {
            background: #001f4d;
            padding: 15px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            text-decoration: underline;
        }

        section {
            padding: 60px 20px;
            max-width: 1100px;
            margin: auto;
        }

        .about, .programs, .why, .register {
            background: white;
            margin-bottom: 40px;
            padding: 40px;
            border-radius: 8px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        h2 {
            color: #002f6c;
            margin-bottom: 20px;
        }

        .program-list, .why-list {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .card {
            background: #f4f6f9;
            padding: 20px;
            border-radius: 6px;
        }

        .card h3 {
            color: #0056b3;
            margin-bottom: 10px;
        }

        form {
            display: grid;
            gap: 15px;
        }

        input, select, textarea, button {
            padding: 12px;
            font-size: 1em;
            border-radius: 5px;
            border: 1px solid #ccc;
        }

        button {
            background: #0056b3;
            color: white;
            border: none;
            cursor: pointer;
            font-weight: bold;
        }

        button:hover {
            background: #003f80;
        }

        footer {
            background: #001f4d;
            color: white;
            text-align: center;
            padding: 20px;
        }

        @media (max-width: 768px) {
            header h1 {
                font-size: 2.2em;
            }
        }
    </style>
</head>

<body>

<header>
    <h1>Université IRGIB Africa</h1>
    <p>Former l’élite africaine de demain</p>
</header>

<nav>
    <a href="#about">À propos</a>
    <a href="#programs">Formations</a>
    <a href="#why">Pourquoi IRGIB</a>
    <a href="#register">Inscription</a>
</nav>

<section id="about" class="about">
    <h2>À propos de l’IRGIB Africa</h2>
    <p>
        L’Université IRGIB Africa est une institution d’excellence dédiée à la formation
        académique et professionnelle des jeunes africains. Elle offre un enseignement de qualité,
        axé sur l’innovation, l’éthique et le leadership.
    </p>
</section>

<section id="programs" class="programs">
    <h2>Nos Formations</h2>
    <div class="program-list">
        <div class="card">
            <h3>Sciences Informatiques</h3>
            <p>Développement, cybersécurité, intelligence artificielle.</p>
        </div>
        <div class="card">
            <h3>Gestion & Management</h3>
            <p>Administration, finance, entrepreneuriat.</p>
        </div>
        <div class="card">
            <h3>Droit & Sciences Politiques</h3>
            <p>Droit des affaires, relations internationales.</p>
        </div>
        <div class="card">
            <h3>Sciences de l’Éducation</h3>
            <p>Formation des enseignants et pédagogie moderne.</p>
        </div>
    </div>
</section>

<section id="why" class="why">
    <h2>Pourquoi choisir IRGIB Africa ?</h2>
    <div class="why-list">
        <div class="card">
            <h3>Excellence académique</h3>
            <p>Un corps professoral qualifié et expérimenté.</p>
        </div>
        <div class="card">
            <h3>Cadre moderne</h3>
            <p>Infrastructures adaptées aux standards internationaux.</p>
        </div>
        <div class="card">
            <h3>Insertion professionnelle</h3>
            <p>Stages, partenariats et accompagnement à l’emploi.</p>
        </div>
    </div>
</section>

<section id="register" class="register">
    <h2>Inscription des étudiants</h2>
    <p>Les parents peuvent inscrire leurs enfants en remplissant le formulaire ci-dessous :</p>

    <form>
        <input type="text" placeholder="Nom du parent" required>
        <input type="email" placeholder="Email du parent" required>
        <input type="tel" placeholder="Téléphone" required>

        <input type="text" placeholder="Nom de l’enfant" required>
        <input type="number" placeholder="Âge de l’enfant" required>

        <select required>
            <option value="">Choisir une formation</option>
            <option>Sciences Informatiques</option>
            <option>Gestion & Management</option>
            <option>Droit & Sciences Politiques</option>
            <option>Sciences de l’Éducation</option>
        </select>

        <textarea rows="4" placeholder="Message ou informations supplémentaires"></textarea>

        <button type="submit">Soumettre l’inscription</button>
    </form>
</section>

<footer>
    <p>© 2025 Université IRGIB Africa – Tous droits réservés</p>
</footer>

</body>
</html>
