# Book-movie-recommendations-system-
It suggests books or movies to users based on their interest and preferences 

Project code
html+css+javascript 
<!DOCTYPE html>

<html lang="en">

<head>

  <meta charset="UTF-8">

  <title>Book & Movie Recommendation System</title>

  <style>

    body {

      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;

      background: linear-gradient(135deg, #d9afd9 0%, #97d9e1 100%);

      text-align: center;

      padding: 30px;

      margin: 0;

      min-height: 100vh;

      display: flex;

      flex-direction: column;

      justify-content: center;

      align-items: center;

    }

    h1 {

      color: #2c2c54;

      margin-bottom: 20px;

    }

    input, select, button {

      padding: 10px 15px;

      margin: 8px;

      border: none;

      border-radius: 10px;

      font-size: 1rem;

      outline: none;

    }

    input, select {

      background: #fff;

      box-shadow: 0px 2px 6px rgba(0,0,0,0.15);

    }

    button {

      background: #6a89cc;

      color: white;

      font-weight: bold;

      cursor: pointer;

      transition: 0.3s;

    }

    button:hover {

      background: #4a69bd;

    }

    .result {

      margin-top: 25px;

      padding: 20px;

      background: #ffffffcc;

      border-radius: 15px;

      box-shadow: 0px 5px 15px rgba(0,0,0,0.2);

      max-width: 500px;

      animation: fadeIn 0.7s ease;

    }

    ul {

      text-align: left;

      margin: 10px auto;

      max-width: 300px;

    }

    @keyframes fadeIn {

      from { opacity: 0; transform: translateY(20px); }

      to { opacity: 1; transform: translateY(0); }

    }

  </style>

</head>

<body>

  <h1>📚 Book & 🎬 Movie Recommendation System</h1>

  <input type="text" id="username" placeholder="Enter your name"><br>

  <select id="type">

    <option value="">Select Type</option>

    <option value="book">Book</option>

    <option value="movie">Movie</option>

  </select><br>

  <select id="language">

    <option value="">Select Language</option>

    <option value="english">English</option>

    <option value="french">French</option>

    <option value="hindi">Hindi</option>

    <option value="spanish">Spanish</option>

    <option value="kannada">Kannada</option>

  </select><br>

  <select id="genre">

    <option value="">Select Genre</option>

    <option value="horror">Horror</option>

    <option value="comedy">Comedy</option>

    <option value="fiction">Fiction</option>

    <option value="romance">Romance</option>

    <option value="action">Action</option>

  </select><br>

  <button onclick="getRecommendation()">Get Recommendation</button>

  <div id="output" class="result"></div>

  <script>

    const recommendations = {

      book: {

        english: {

          horror: ["The Shining", "It", "Dracula", "Frankenstein", "The Haunting of Hill House"],

          comedy: ["Good Omens", "The Hitchhiker's Guide to the Galaxy", "Bossypants", "Catch-22", "Bridget Jones's Diary"],

          fiction: ["To Kill a Mockingbird", "1984", "The Great Gatsby", "Life of Pi", "The Book Thief"],

          romance: ["Pride and Prejudice", "Me Before You", "The Notebook", "Twilight", "Outlander"],

          action: ["The Bourne Identity", "Jurassic Park", "The Hunger Games", "Ready Player One", "Casino Royale"]

        },

        french: {

          horror: ["L'Échine du Diable", "La Nuit des Temps", "L'Empire des Loups", "Les Rivières Pourpres", "Maléfique"],

          comedy: ["Le Petit Nicolas", "Astérix et Obélix", "Le Dîner de Cons", "La Doublure", "Bienvenue chez les Ch'tis"],

          fiction: ["Le Petit Prince", "Les Misérables", "Madame Bovary", "La Peste", "Germinal"],

          romance: ["Manon Lescaut", "La Dame aux Camélias", "L'Amant", "Bonjour Tristesse", "Anna Karénine (version française)"],

          action: ["OSS 117", "Banlieue 13", "Largo Winch", "Les Lyonnais", "Le Transporteur"]

        },

        hindi: {

          horror: ["भूत", "राज़", "तुम्बाड", "1920", "मक़बूल"],

          comedy: ["गोलमाल", "चुपके चुपके", "अंदाज़ अपना अपना", "हेरा फेरी", "पड़ोसन"],

          fiction: ["गुनाहों का देवता", "राग दरबारी", "मधुशाला", "गोदान", "नीलिमा"],

          romance: ["दिलवाले दुल्हनिया ले जाएंगे", "कुछ कुछ होता है", "मोहब्बतें", "वीर-ज़ारा", "हम दिल दे चुके सनम"],

          action: ["शोले", "धूम", "वार", "क्रिश", "सिंघम"]

        },

        spanish: {

          horror: ["La Sombra del Viento", "El Cuarto de Atrás", "Los Caminos del Horror", "El Espinazo del Diablo", "La Casa de los Espíritus"],

          comedy: ["Don Quijote de la Mancha", "Tres Metros Sobre el Cielo", "No se Aceptan Devoluciones", "Ocho Apellidos Vascos", "El Crimen Ferpecto"],

          fiction: ["Cien Años de Soledad", "La Ciudad y los Perros", "Rayuela", "El Amor en los Tiempos del Cólera", "Pedro Páramo"],

          romance: ["Como Agua para Chocolate", "Marina", "La Reina del Sur", "El Tiempo Entre Costuras", "Brida"],

          action: ["Y Tu Mamá También", "El Secreto de Sus Ojos", "Relatos Salvajes", "Contratiempo", "Celda 211"]

        },

        kannada: {

          horror: ["ಶಿವಾಜಿ ಸುರತ್ಕಲ್", "6-5=2", "ಶ್ರಾವಣ ಮಂಗಳ", "ಭೂತಾಯನ ಮಗು", "ಮನೆ"],

          comedy: ["ಮಿಸ್ಟರ್ & ಮಿಸೆಸ್ ರಾಮಾಚಾರಿ", "ರಾಜಕುಮಾರಿ", "ಕೋಟಿಗೊಬ್ಬ", "ಗಾಲಿ ಪಟ", "ಅಮರಾವತಿ"],

          fiction: ["ಮಂಕುತಿಮ್ಮನ ಕಗ್ಗ", "ಮಲೆಗಳಲ್ಲಿ ಮದುಮಗಳು", "ಭೂತಯ್ಯನ ಮಗ", "ಕವಿರಾಜಮಾರ್ಗ", "ಸಮಗ್ರ ರಾಮಾಯಣ"],

          romance: ["ಮುಗಿಯದ ಕಥೆ", "ಸಂಸಾರ", "ಮೆಲೆಕುಳಿಯುವ ಹೂವು", "ಮಲ್ಲಿಗೆ ಹೂವು", "ಪ್ರೇಮಲೋಕ"],

          action: ["ಟಗರು", "ಉಗ್ರಂ", "ಕೆ.ಜಿ.ಎಫ್", "ಆಪರೇಷನ್ ಡೈಮಂಡ್ ರಾಕೆಟ್", "ಭರತ್"]

        }

      },

      movie: {

        english: {

          horror: ["The Conjuring", "Insidious", "Hereditary", "The Exorcist", "A Quiet Place"],

          comedy: ["Home Alone", "Mr. Bean's Holiday", "The Mask", "Superbad", "The Hangover"],

          fiction: ["Inception", "Interstellar", "Avatar", "The Matrix", "The Lord of the Rings"],

          romance: ["Titanic", "La La Land", "Notting Hill", "The Fault in Our Stars", "The Vow"],

          action: ["Avengers: Endgame", "The Dark Knight", "Gladiator", "Mad Max: Fury Road", "John Wick"]

        },

        french: {

          horror: ["Martyrs", "Haute Tension", "Grave", "Les Yeux Sans Visage", "Calvaire"],

          comedy: ["Intouchables", "Bienvenue chez les Ch'tis", "Le Prénom", "OSS 117", "Amélie"],

          fiction: ["Amélie", "Micmacs", "Les Choristes", "La Belle et la Bête", "Le Fabuleux Destin d'Amélie Poulain"],

          romance: ["Amour", "La Vie d'Adèle", "Romantics Anonymous", "Un Homme et Une Femme", "Jeux d'enfants"],

          action: ["Banlieue 13", "Largo Winch", "Taxi", "Taken", "Les Lyonnais"]

        },

        hindi: {

          horror: ["स्त्री", "भूल भुलैया", "राज़", "1920", "रात"],

          comedy: ["3 इडियट्स", "पीके", "हेरा फेरी", "वेलकम", "गोलमाल"],

          fiction: ["तारे ज़मीन पर", "पीके", "लगान", "आनंद", "स्वदेस"],

          romance: ["दिलवाले दुल्हनिया ले जाएंगे", "कुछ कुछ होता है", "मोहब्बतें", "वीर-ज़ारा", "जब वी मेट"],

          action: ["शोले", "धूम", "क्रिश", "सिंघम", "वार"]

        },

        spanish: {

          horror: ["REC", "Verónica", "Los Otros", "La Casa Muda", "Malasaña 32"],

          comedy: ["Ocho Apellidos Vascos", "Toc Toc", "Perfectos Desconocidos", "No Manches Frida", "No se Aceptan Devoluciones"],

          fiction: ["El Laberinto del Fauno", "Mar Adentro", "La Piel que Habito", "Tiempo Después", "Lo Imposible"],

          romance: ["Tres Metros Sobre el Cielo", "Palmeras en la Nieve", "A Tres Metros Sobre el Cielo", "La Reina del Sur", "Como Agua para Chocolate"],

          action: ["El Secreto de Sus Ojos", "Celda 211", "Contratiempo", "La Cara Oculta", "Relatos Salvajes"]

        },

        kannada: {

          horror: ["6-5=2", "ಶಿವಾಜಿ ಸುರತ್ಕಲ್", "ಮನೆ", "ಭೂತಾಯನ ಮಗ", "ಭೂತಾಯನ ಮಗುವು"],

          comedy: ["ಮಿಸ್ಟರ್ & ಮಿಸೆಸ್ ರಾಮಾಚಾರಿ", "ರಾಜಕುಮಾರಿ", "ಕೋಟಿಗೊಬ್ಬ", "ಗಾಲಿ ಪಟ", "ಅಮರಾವತಿ"],

          fiction: ["ಮಂಕುತಿಮ್ಮನ ಕಗ್ಗ", "ಮಲೆಗಳಲ್ಲಿ ಮದುಮಗಳು", "ಕವಿರಾಜಮಾರ್ಗ", "ಸಮಗ್ರ ರಾಮಾಯಣ", "ಭೂತಯ್ಯನ ಮಗ"],

          romance: ["ಮುಗಿಯದ ಕಥೆ", "ಸಂಸಾರ", "ಮಲ್ಲಿಗೆ ಹೂವು", "ಮೆಲೆಕುಳಿಯುವ ಹೂವು", "ಪ್ರೇಮಲೋಕ"],

          action: ["ಟಗರು", "ಉಗ್ರಂ", "ಕೆ.ಜಿ.ಎಫ್", "ಭರತ್", "ಆಪರೇಷನ್ ಡೈಮಂಡ್ ರಾಕೆಟ್"]

        }

      }

    };

    function getRecommendation() {

      let name = document.getElementById("username").value.trim();

      let type = document.getElementById("type").value;

      let language = document.getElementById("language").value;

      let genre = document.getElementById("genre").value;

      let outputDiv = document.getElementById("output");

      if (!name || !type || !language || !genre) {

        outputDiv.innerHTML = "<b>Please fill all fields 😊</b>";

        return;

      }

      let recs = recommendations[type][language][genre];

      let message = type === "book" ? "Enjoy reading 📖" : "Enjoy watching 🎬";

      outputDiv.innerHTML = `

        <h3>Hello ${name}!</h3>

        Here are your ${type} recommendations:<br>

        <ul>${recs.map(item => `<li>${item}</li>`).join('')}</ul>

        <p><b>${message}</b></p>

      `;

    }

  </script>

</body>

</html>