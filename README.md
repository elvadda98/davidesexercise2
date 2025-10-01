<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>English Vocabulary Game</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #6a93cb 0%, #a4bfef 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1100px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.2em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 20px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 15px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 500px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f5f7fa, #e8f4f2);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .word-bank h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 8px 15px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 14px;
            box-shadow: 0 3px 10px rgba(74, 111, 165, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(74, 111, 165, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 20px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            font-size: 1.2em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #4CAF50;
            background: #e8f5e8;
        }

        .fill-blank.incorrect {
            border-color: #f44336;
            background: #ffeaea;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 12px;
            margin-top: 15px;
        }

        .option {
            padding: 12px 18px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #4a6fa5;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .option.selected {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }

        .option.correct {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #4a6fa5;
            font-size: 1.2em;
        }

        .match-item {
            padding: 12px;
            margin: 6px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
            font-size: 14px;
        }

        .match-item:hover {
            border-color: #4a6fa5;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .match-item.selected {
            background: #e8f4f2;
            border-color: #4a6fa5;
        }

        .match-item.matched {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #f44336, #ff7961);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 20px;
            padding: 18px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #4a6fa5;
            margin-bottom: 8px;
            font-size: 1.3em;
            border-bottom: 2px solid #4a6fa5;
            padding-bottom: 6px;
        }

        .vocabulary-item p {
            margin-bottom: 6px;
            line-height: 1.5;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #4a6fa5;
            margin-top: 8px;
        }

        .uk-flag {
            display: inline-block;
            width: 20px;
            height: 15px;
            background: linear-gradient(to bottom, #012169 33%, #FFFFFF 33%, #FFFFFF 66%, #C8102E 66%);
            margin-right: 8px;
            border-radius: 2px;
            vertical-align: middle;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
                margin-bottom: 5px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
            
            .word-option {
                font-size: 12px;
                padding: 6px 12px;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/12</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> English Vocabulary Game</h1>
            <p>Learn and practice these English words and phrases!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">English Vocabulary</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3><span class="uk-flag"></span>moan</h3>
                    <p><strong>Definition:</strong> To complain or grumble; to make a long, low sound of pain or suffering.</p>
                    <p><strong>Part of Speech:</strong> verb/noun</p>
                    <p class="example"><strong>Example:</strong> "He always moans about having too much work to do."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="uk-flag"></span>self-employed</h3>
                    <p><strong>Definition:</strong> Working for oneself as a freelancer or the owner of a business rather than for an employer.</p>
                    <p><strong>Part of Speech:</strong> adjective</p>
                    <p class="example"><strong>Example:</strong> "As a self-employed graphic designer, she can choose her own hours."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="uk-flag"></span>revenue</h3>
                    <p><strong>Definition:</strong> Income, especially when of a company or organization and of a substantial nature.</p>
                    <p><strong>Part of Speech:</strong> noun</p>
                    <p class="example"><strong>Example:</strong> "The company's revenue increased by 15% this year."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="uk-flag"></span>stable</h3>
                    <p><strong>Definition:</strong> Not likely to change or fail; firmly established.</p>
                    <p><strong>Part of Speech:</strong> adjective</p>
                    <p class="example"><strong>Example:</strong> "After many changes, she finally found a stable job."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="uk-flag"></span>lorry</h3>
                    <p><strong>Definition:</strong> A large, heavy motor vehicle for transporting goods or troops (British English for truck).</p>
                    <p><strong>Part of Speech:</strong> noun</p>
                    <p class="example"><strong>Example:</strong> "The lorry was carrying furniture to the new house."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="uk-flag"></span>drivers</h3>
                    <p><strong>Definition:</strong> People who operate and control the movement of a vehicle.</p>
                    <p><strong>Part of Speech:</strong> noun</p>
                    <p class="example"><strong>Example:</strong> "Delivery drivers work long hours during the holiday season."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="uk-flag"></span>foreigners</h3>
                    <p><strong>Definition:</strong> People who come from a different country.</p>
                    <p><strong>Part of Speech:</strong> noun</p>
                    <p class="example"><strong>Example:</strong> "Many foreigners visit London to see the famous landmarks."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="uk-flag"></span>a bit</h3>
                    <p><strong>Definition:</strong> A small amount or degree; slightly.</p>
                    <p><strong>Part of Speech:</strong> adverb/phrase</p>
                    <p class="example"><strong>Example:</strong> "I'm a bit tired after working all day."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="uk-flag"></span>find</h3>
                    <p><strong>Definition:</strong> To discover or encounter something by chance or search.</p>
                    <p><strong>Part of Speech:</strong> verb</p>
                    <p class="example"><strong>Example:</strong> "I need to find my keys before we can leave."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3><span class="uk-flag"></span>supply and demand</h3>
                    <p><strong>Definition:</strong> An economic model that determines price in a market based on the availability of products and the desire for them.</p>
                    <p><strong>Part of Speech:</strong> noun phrase</p>
                    <p class="example"><strong>Example:</strong> "The price of houses is determined by supply and demand."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">moan</span>
                    <span class="word-option">self-employed</span>
                    <span class="word-option">revenue</span>
                    <span class="word-option">stable</span>
                    <span class="word-option">lorry</span>
                    <span class="word-option">drivers</span>
                    <span class="word-option">foreigners</span>
                    <span class="word-option">a bit</span>
                    <span class="word-option">find</span>
                    <span class="word-option">supply and demand</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="moan" onclick="selectMatch(this)">moan</div>
                    <div class="match-item" data-word="self-employed" onclick="selectMatch(this)">self-employed</div>
                    <div class="match-item" data-word="revenue" onclick="selectMatch(this)">revenue</div>
                    <div class="match-item" data-word="stable" onclick="selectMatch(this)">stable</div>
                    <div class="match-item" data-word="lorry" onclick="selectMatch(this)">lorry</div>
                    <div class="match-item" data-word="drivers" onclick="selectMatch(this)">drivers</div>
                    <div class="match-item" data-word="foreigners" onclick="selectMatch(this)">foreigners</div>
                    <div class="match-item" data-word="a bit" onclick="selectMatch(this)">a bit</div>
                    <div class="match-item" data-word="find" onclick="selectMatch(this)">find</div>
                    <div class="match-item" data-word="supply and demand" onclick="selectMatch(this)">supply and demand</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <div class="question">
                <h3>Question 1: What does "moan" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To sing happily</div>
                    <div class="option" onclick="selectOption(this, true)">To complain or grumble</div>
                    <div class="option" onclick="selectOption(this, false)">To work quickly</div>
                    <div class="option" onclick="selectOption(this, false)">To travel far</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2: A "self-employed" person:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Works for a large company</div>
                    <div class="option" onclick="selectOption(this, true)">Works for themselves</div>
                    <div class="option" onclick="selectOption(this, false)">Doesn't work at all</div>
                    <div class="option" onclick="selectOption(this, false)">Works for the government</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3: "Revenue" refers to:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Expenses of a company</div>
                    <div class="option" onclick="selectOption(this, true)">Income of a company</div>
                    <div class="option" onclick="selectOption(this, false)">Employees of a company</div>
                    <div class="option" onclick="selectOption(this, false)">Products of a company</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4: If something is "stable", it is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Constantly changing</div>
                    <div class="option" onclick="selectOption(this, true)">Firm and not likely to change</div>
                    <div class="option" onclick="selectOption(this, false)">Very expensive</div>
                    <div class="option" onclick="selectOption(this, false)">Completely broken</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5: A "lorry" is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A small car</div>
                    <div class="option" onclick="selectOption(this, true)">A large vehicle for transporting goods</div>
                    <div class="option" onclick="selectOption(this, false)">A type of bicycle</div>
                    <div class="option" onclick="selectOption(this, false)">A train carriage</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6: "Drivers" are people who:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Fix vehicles</div>
                    <div class="option" onclick="selectOption(this, true)">Operate and control vehicles</div>
                    <div class="option" onclick="selectOption(this, false)">Design roads</div>
                    <div class="option" onclick="selectOption(this, false)">Sell cars</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 7: "Foreigners" are:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">People from your own country</div>
                    <div class="option" onclick="selectOption(this, true)">People from other countries</div>
                    <div class="option" onclick="selectOption(this, false)">Government officials</div>
                    <div class="option" onclick="selectOption(this, false)">Local residents</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 8: "A bit" means:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A lot</div>
                    <div class="option" onclick="selectOption(this, true)">A small amount</div>
                    <div class="option" onclick="selectOption(this, false)">Nothing</div>
                    <div class="option" onclick="selectOption(this, false)">Everything</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 9: To "find" something means to:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Lose it</div>
                    <div class="option" onclick="selectOption(this, true)">Discover or encounter it</div>
                    <div class="option" onclick="selectOption(this, false)">Forget about it</div>
                    <div class="option" onclick="selectOption(this, false)">Destroy it</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 10: "Supply and demand" is:</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A type of vehicle</div>
                    <div class="option" onclick="selectOption(this, true)">An economic model that determines price</div>
                    <div class="option" onclick="selectOption(this, false)">A government policy</div>
                    <div class="option" onclick="selectOption(this, false)">A cooking method</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "moan", text: "To complain or grumble; make a sound of pain" },
            { meaning: "self-employed", text: "Working for oneself rather than an employer" },
            { meaning: "revenue", text: "Income, especially of a company or organization" },
            { meaning: "stable", text: "Not likely to change or fail; firmly established" },
            { meaning: "lorry", text: "A large, heavy motor vehicle for transporting goods" },
            { meaning: "drivers", text: "People who operate and control vehicles" },
            { meaning: "foreigners", text: "People who come from a different country" },
            { meaning: "a bit", text: "A small amount or degree; slightly" },
            { meaning: "find", text: "To discover or encounter something" },
            { meaning: "supply and demand", text: "Economic model determining price based on availability and desire" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "He always <input type='text' class='fill-blank' data-answer='moans' placeholder='answer'> about having too much work to do.", answer: "moans" },
            { text: "As a <input type='text' class='fill-blank' data-answer='self-employed' placeholder='answer'> graphic designer, she can choose her own hours.", answer: "self-employed" },
            { text: "The company's <input type='text' class='fill-blank' data-answer='revenue' placeholder='answer'> increased by 15% this year.", answer: "revenue" },
            { text: "After many changes, she finally found a <input type='text' class='fill-blank' data-answer='stable' placeholder='answer'> job.", answer: "stable" },
            { text: "The <input type='text' class='fill-blank' data-answer='lorry' placeholder='answer'> was carrying furniture to the new house.", answer: "lorry" },
            { text: "Delivery <input type='text' class='fill-blank' data-answer='drivers' placeholder='answer'> work long hours during the holiday season.", answer: "drivers" },
            { text: "Many <input type='text' class='fill-blank' data-answer='foreigners' placeholder='answer'> visit London to see the famous landmarks.", answer: "foreigners" },
            { text: "I'm <input type='text' class='fill-blank' data-answer='a bit' placeholder='answer'> tired after working all day.", answer: "a bit" },
            { text: "I need to <input type='text' class='fill-blank' data-answer='find' placeholder='answer'> my keys before we can leave.", answer: "find" },
            { text: "The price of houses is determined by <input type='text' class='fill-blank' data-answer='supply and demand' placeholder='answer'>.", answer: "supply and demand" },
            { text: "Stop <input type='text' class='fill-blank' data-answer='moaning' placeholder='answer'> and help me with this project.", answer: "moaning" },
            { text: "It's <input type='text' class='fill-blank' data-answer='a bit' placeholder='answer'> cold today, so wear a jacket.", answer: "a bit" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences
            const shuffledSentences = shuffleArray([...sentences]);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Question ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                if (userAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>
