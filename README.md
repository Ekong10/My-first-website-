# My-first-website-
Where you get the best fund fact
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Random Interesting Facts</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            padding: 20px;
            transition: background 0.8s ease;
        }

        .container {
            max-width: 600px;
            width: 100%;
            background: white;
            border-radius: 20px;
            padding: 50px 40px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            text-align: center;
            animation: slideIn 0.6s ease;
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
            font-size: 28px;
        }

        .category {
            display: inline-block;
            background: #667eea;
            color: white;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
            margin-bottom: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .fact-box {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            padding: 30px;
            border-radius: 15px;
            margin: 20px 0;
            font-size: 18px;
            line-height: 1.8;
            color: #333;
            border-left: 5px solid #667eea;
            min-height: 120px;
            display: flex;
            align-items: center;
            justify-content: center;
            animation: fadeIn 0.8s ease;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }

        .button-group {
            display: flex;
            gap: 15px;
            margin-top: 30px;
            justify-content: center;
            flex-wrap: wrap;
        }

        button {
            padding: 12px 30px;
            font-size: 16px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-weight: bold;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .btn-next {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            flex: 1;
            min-width: 150px;
        }

        .btn-next:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(102, 126, 234, 0.4);
        }

        .btn-next:active {
            transform: translateY(-1px);
        }

        .btn-copy {
            background: #f0f0f0;
            color: #667eea;
            flex: 1;
            min-width: 150px;
        }

        .btn-copy:hover {
            background: #e0e0e0;
            transform: translateY(-3px);
        }

        .fact-counter {
            color: #999;
            font-size: 14px;
            margin-top: 20px;
        }

        .emoji {
            font-size: 40px;
            margin-bottom: 15px;
        }

        .copy-feedback {
            display: none;
            color: #667eea;
            font-size: 14px;
            margin-top: 10px;
            animation: fadeIn 0.4s ease;
        }

        .copy-feedback.show {
            display: block;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🌟 Random Interesting Facts</h1>
        <div class="emoji" id="emoji">🌍</div>
        <div class="category" id="category">Science</div>
        
        <div class="fact-box" id="factBox">
            Loading a fascinating fact...
        </div>

        <div class="button-group">
            <button class="btn-next" onclick="getRandomFact()">Get New Fact 🔄</button>
            <button class="btn-copy" onclick="copyToClipboard()">Copy 📋</button>
        </div>

        <div class="copy-feedback" id="copyFeedback">✓ Copied to clipboard!</div>
        <div class="fact-counter" id="counter">Fact #1 of 50</div>
    </div>

    <script>
        const facts = [
            {
                text: "Honey never spoils. Archaeologists have found 3,000-year-old honey in Egyptian tombs that was still perfectly edible!",
                category: "Nature",
                emoji: "🍯"
            },
            {
                text: "A group of flamingos is called a 'flamboyance'. This perfectly describes their vibrant and showy nature!",
                category: "Animals",
                emoji: "🦩"
            },
            {
                text: "Octopuses have three hearts—two pump blood to the gills, while the third pumps it to the rest of the body.",
                category: "Animals",
                emoji: "🐙"
            },
            {
                text: "The smell of bananas and apples can help you lose weight. The scent tricks your brain into thinking you've eaten them!",
                category: "Science",
                emoji: "🍌"
            },
            {
                text: "Venus rotates so slowly that a day on Venus is longer than a year on Venus!",
                category: "Space",
                emoji: "🪐"
            },
            {
                text: "A single bolt of lightning contains enough energy to toast 100,000 slices of bread.",
                category: "Science",
                emoji: "⚡"
            },
            {
                text: "Cows have best friends and get stressed when they're separated from them.",
                category: "Animals",
                emoji: "🐄"
            },
            {
                text: "The Great Wall of China isn't actually visible from space with the naked eye, contrary to popular belief.",
                category: "Geography",
                emoji: "🧱"
            },
            {
                text: "Pearls dissolve in vinegar. So if you ever need to prove that pearl jewelry is real, this is one way to test it!",
                category: "Science",
                emoji: "🦪"
            },
            {
                text: "A fingerprint is a guaranteed unique identifier—no two people, even identical twins, have the same fingerprints.",
                category: "Science",
                emoji: "👆"
            },
            {
                text: "Cleopatra lived closer to the invention of the iPhone than to the construction of the Great Pyramid.",
                category: "History",
                emoji: "👑"
            },
            {
                text: "Your nose can remember 50,000 different scents, but you can only recall about 50 specific odors.",
                category: "Human Body",
                emoji: "👃"
            },
            {
                text: "The shortest war in history lasted only 38 minutes—between Britain and Zanzibar in 1896.",
                category: "History",
                emoji: "⚔️"
            },
            {
                text: "Bananas are berries, but strawberries aren't. Botanically speaking, bananas are true berries!",
                category: "Nature",
                emoji: "🍓"
            },
            {
                text: "A group of porcupines is called a 'prickle', and a group of hedgehogs is called a 'fluffle'.",
                category: "Animals",
                emoji: "🦔"
            },
            {
                text: "The human brain uses 20% of the body's energy despite only being 2% of its weight.",
                category: "Human Body",
                emoji: "🧠"
            },
            {
                text: "Slime eels can produce enough slime in seconds to fill a bucket. They use it to escape predators.",
                category: "Animals",
                emoji: "🦀"
            },
            {
                text: "Cold water isn't actually blue—it's colorless, but large bodies absorb red wavelengths, making it appear blue.",
                category: "Science",
                emoji: "💧"
            },
            {
                text: "Tardigrades (water bears) can survive in the vacuum of space and extreme temperatures. They're nearly indestructible!",
                category: "Animals",
                emoji: "🔬"
            },
            {
                text: "The Eiffel Tower was originally intended to be a temporary structure for the 1889 World's Fair.",
                category: "History",
                emoji: "🗼"
            },
            {
                text: "A day on Mercury is longer than a Mercurian year because it rotates so slowly.",
                category: "Space",
                emoji: "☀️"
            },
            {
                text: "Wombat poop is cube-shaped to prevent it from rolling away. Nature's perfect design!",
                category: "Animals",
                emoji: "🦘"
            },
            {
                text: "The mantis shrimp can see 16 types of color receptors—humans can only see 3!",
                category: "Animals",
                emoji: "🦐"
            },
            {
                text: "Lightning strikes Earth approximately 44 times per second.",
                category: "Science",
                emoji: "⚡"
            },
            {
                text: "A jiffy is an actual unit of time equal to the time light takes to travel 1 centimeter.",
                category: "Science",
                emoji: "⏱️"
            },
            {
                text: "Honey bees perform a 'waggle dance' to communicate the location of flowers to other bees.",
                category: "Animals",
                emoji: "🐝"
            },
            {
                text: "The human eye can distinguish approximately 10 million different colors.",
                category: "Human Body",
                emoji: "👁️"
            },
            {
                text: "A million seconds is about 11 days; a billion seconds is about 31 years.",
                category: "Science",
                emoji: "🔢"
            },
            {
                text: "Giraffes have no vocal cords but communicate through infrasound—sounds below human hearing range.",
                category: "Animals",
                emoji: "🦒"
            },
            {
                text: "The Northern Lights are caused by charged particles from the sun colliding with Earth's atmosphere.",
                category: "Space",
                emoji: "🌌"
            },
            {
                text: "Axolotls can regenerate lost limbs, eyes, and even parts of their brain.",
                category: "Animals",
                emoji: "🦎"
            },
            {
                text: "A single cloud can weigh as much as 100 elephants despite floating in the sky.",
                category: "Nature",
                emoji: "☁️"
            },
            {
                text: "The word 'queue' is pronounced the same as its first letter 'Q'.",
                category: "Language",
                emoji: "🔤"
            },
            {
                text: "Dolphins have names for each other and call out to one another by name.",
                category: "Animals",
                emoji: "🐬"
            },
            {
                text: "The oldest known recipe is for beer, dating back to ancient Mesopotamia around 4000 BCE.",
                category: "History",
                emoji: "🍺"
            },
            {
                text: "A cockroach can survive for a week without its head because it breathes through spiracles in its body.",
                category: "Animals",
                emoji: "🪳"
            },
            {
                text: "Sunflowers face the sun as it moves across the sky—a process called heliotropism.",
                category: "Nature",
                emoji: "🌻"
            },
            {
                text: "The Australian lungfish can breathe air and has remained virtually unchanged for 100 million years.",
                category: "Animals",
                emoji: "🐠"
            },
            {
                text: "A year on Pluto lasts 248 Earth years. Talk about a long orbit!",
                category: "Space",
                emoji: "🪐"
            },
            {
                text: "The human body replaces approximately 330 billion cells per day.",
                category: "Human Body",
                emoji: "🧬"
            },
            {
                text: "Cats have over 30 muscles in each ear and can rotate them 180 degrees independently.",
                category: "Animals",
                emoji: "🐱"
            },
            {
                text: "The Amazon rainforest produces about 20% of the world's oxygen.",
                category: "Geography",
                emoji: "🌳"
            },
            {
                text: "Butterflies taste with their feet to find out whether the plant they sit on is good to lay eggs on.",
                category: "Animals",
                emoji: "🦋"
            },
            {
                text: "A chameleon's eyes can move independently, allowing it to see in two directions at once.",
                category: "Animals",
                emoji: "🦎"
            },
            {
                text: "The temperature at the sun's core is about 27 million degrees Fahrenheit.",
                category: "Space",
                emoji: "☀️"
            },
            {
                text: "Snakes can dislocate their jaws to swallow prey much larger than their head.",
                category: "Animals",
                emoji: "🐍"
            },
            {
                text: "A diamond is an investment that can last forever—they never wear out.",
                category: "Science",
                emoji: "💎"
            },
            {
                text: "The first webcam was created to monitor a coffee pot in the 1990s.",
                category: "Technology",
                emoji: "☕"
            },
            {
                text: "Elephants are one of the few animals that can recognize themselves in a mirror.",
                category: "Animals",
                emoji: "🐘"
            },
            {
                text: "A group of owls is called a 'parliament'—perfect for wise old birds!",
                category: "Animals",
                emoji: "🦉"
            }
        ];

        let currentFactIndex = 0;

        function getRandomFact() {
            currentFactIndex = Math.floor(Math.random() * facts.length);
            displayFact();
        }

        function displayFact() {
            const fact = facts[currentFactIndex];
            const factBox = document.getElementById('factBox');
            const emoji = document.getElementById('emoji');
            const category = document.getElementById('category');
            const counter = document.getElementById('counter');

            factBox.textContent = fact.text;
            emoji.textContent = fact.emoji;
            category.textContent = fact.category;
            counter.textContent = `Fact #${currentFactIndex + 1} of ${facts.length}`;

            // Change background color based on category
            changeBackgroundByCategory(fact.category);
        }

        function changeBackgroundByCategory(category) {
            const body = document.body;
            const colors = {
                'Science': 'linear-gradient(135deg, #667eea 0%, #764ba2 100%)',
                'Animals': 'linear-gradient(135deg, #f093fb 0%, #f5576c 100%)',
                'Space': 'linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%)',
                'Nature': 'linear-gradient(135deg, #11998e 0%, #38ef7d 100%)',
                'Geography': 'linear-gradient(135deg, #0093E9 0%, #80D0C7 100%)',
                'History': 'linear-gradient(135deg, #8B4513 0%, #D2691E 100%)',
                'Human Body': 'linear-gradient(135deg, #FD6E6E 0%, #FFD89B 100%)',
                'Language': 'linear-gradient(135deg, #a8edea 0%, #fed6e3 100%)',
                'Technology': 'linear-gradient(135deg, #fa709a 0%, #fee140 100%)'
            };

            body.style.background = colors[category] || colors['Science'];
        }

        // Load first fact on page load
        window.addEventListener('load', () => {
            getRandomFact();
        });

        function copyToClipboard() {
            const fact = facts[currentFactIndex];
            const textToCopy = `${fact.text}\n\n— ${fact.category} Fact ${fact.emoji}`;
            
            navigator.clipboard.writeText(textToCopy).then(() => {
                const feedback = document.getElementById('copyFeedback');
                feedback.classList.add('show');
                
                setTimeout(() => {
                    feedback.classList.remove('show');
                }, 2000);
            });
        }
    </script>
</body>
</html>