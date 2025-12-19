# healthchecks
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>HealthCheck: Spot the Facts, Skip the Myths</title>
    <style>
        /* Basic Reset & Styles */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f9f9f9;
            color: #333;
        }

        header {
            background-color: #4CAF50;
            color: white;
            padding: 2rem;
            text-align: center;
        }

        nav {
            display: flex;
            justify-content: center;
            gap: 2rem;
            background-color: #388E3C;
            padding: 1rem 0;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: bold;
        }

        section {
            padding: 2rem;
            max-width: 900px;
            margin: auto;
        }

        h2 {
            color: #4CAF50;
            margin-bottom: 1rem;
        }

        /* Myth Cards */
        .myth-cards {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
        }

        .myth-card {
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            flex: 1 1 250px;
            padding: 1rem;
            cursor: pointer;
            transition: transform 0.2s;
        }

        .myth-card:hover {
            transform: scale(1.02);
        }

        .myth-answer {
            display: none;
            margin-top: 1rem;
            font-weight: bold;
            color: #d32f2f;
        }

        /* Quiz */
        .quiz-question {
            margin-bottom: 1rem;
        }

        button {
            padding: 0.5rem 1rem;
            margin-top: 0.5rem;
            border: none;
            border-radius: 4px;
            background-color: #4CAF50;
            color: white;
            cursor: pointer;
            transition: background 0.2s;
        }

        button:hover {
            background-color: #388E3C;
        }

        .quiz-feedback {
            margin-top: 0.5rem;
            font-weight: bold;
        }

        /* Resources */
        ul.resources {
            list-style-type: none;
            padding-left: 0;
        }

        ul.resources li {
            margin-bottom: 0.5rem;
        }

        ul.resources li a {
            text-decoration: none;
            color: #4CAF50;
        }
    </style>
</head>
<body>

<header>
    <h1>HealthCheck</h1>
    <p>Spot the Facts, Skip the Myths</p>
</header>

<nav>
    <a href="#myths">Myth-Busting</a>
    <a href="#quiz">Quiz</a>
    <a href="#resources">Resources</a>
</nav>

<!-- Myth-Busting Section -->
<section id="myths">
    <h2>Myth-Busting</h2>
    <div class="myth-cards">
        <div class="myth-card">
            <p><strong>Myth:</strong> Vaccines cause autism.</p>
            <p class="myth-answer">Fact: Multiple studies have shown no link between vaccines and autism. Vaccines are safe and effective. (CDC)</p>
        </div>
        <div class="myth-card">
            <p><strong>Myth:</strong> Detox teas remove toxins from your body.</p>
            <p class="myth-answer">Fact: Your liver and kidneys naturally detox your body. Detox teas are unnecessary and can be harmful. (Harvard Health)</p>
        </div>
        <div class="myth-card">
            <p><strong>Myth:</strong> You can catch COVID-19 from 5G networks.</p>
            <p class="myth-answer">Fact: Viruses cannot spread through radio waves or 5G networks. COVID-19 spreads through respiratory droplets. (WHO)</p>
        </div>
    </div>
</section>

<!-- Quiz Section -->
<section id="quiz">
    <h2>Interactive Quiz</h2>
    <div class="quiz-question">
        <p>1. Does drinking bleach cure illnesses?</p>
        <button onclick="checkAnswer(this, false)">Yes</button>
        <button onclick="checkAnswer(this, true)">No</button>
        <p class="quiz-feedback"></p>
    </div>
    <div class="quiz-question">
        <p>2. Is it safe to skip vaccines if everyone else is vaccinated?</p>
        <button onclick="checkAnswer(this, false)">Yes</button>
        <button onclick="checkAnswer(this, true)">No</button>
        <p class="quiz-feedback"></p>
    </div>
</section>

<!-- Resources Section -->
<section id="resources">
    <h2>Resources</h2>
    <ul class="resources">
        <li><a href="https://www.cdc.gov" target="_blank">CDC - Centers for Disease Control and Prevention</a></li>
        <li><a href="https://www.who.int" target="_blank">WHO - World Health Organization</a></li>
        <li><a href="https://www.health.harvard.edu" target="_blank">Harvard Health</a></li>
        <li><a href="https://www.fda.gov" target="_blank">FDA - Food and Drug Administration</a></li>
    </ul>
</section>

<script>
    // Toggle myth answers
    const mythCards = document.querySelectorAll('.myth-card');
    mythCards.forEach(card => {
        card.addEventListener('click', () => {
            const answer = card.querySelector('.myth-answer');
            answer.style.display = (answer.style.display === 'block') ? 'none' : 'block';
        });
    });

    // Quiz function
    function checkAnswer(button, isCorrect) {
        const feedback = button.parentElement.querySelector('.quiz-feedback');
        if (isCorrect) {
            feedback.textContent = "✅ Correct!";
            feedback.style.color = "green";
        } else {
            feedback.textContent = "❌ Incorrect. Try again!";
            feedback.style.color = "red";
        }
    }
</script>

</body>
</html>

