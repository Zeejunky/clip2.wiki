// Define the HTML content
const htmlContent = `
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Google Chrome Shortcuts</title>
    <link rel="icon" type="image/png" href="chrome-icon.png"> <!-- Replace 'chrome-icon.png' with the actual path to your icon image -->
    <style>
        /* Add common CSS styles */
        body {
            background-color: #fff;
            font-family: Arial, sans-serif;
        }

        /* Define a column container for the GUI windows */
        .column-container {
            display: flex;
            justify-content: space-between;
            max-width: 800px;
            margin: 20px auto;
            padding: 0 20px;
        }

        /* Define styles for each GUI window */
        .search-bar {
            flex: 1;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
            margin-right: 10px;
        }

        /* Style the search buttons */
        .search-btn {
            background-color: #4285f4;
            color: #fff;
            padding: 8px 12px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }

        /* Add styles for the shortcuts cheat sheet */
        .shortcuts {
            padding: 20px;
            border: 1px solid #ccc;
            border-radius: 5px;
            margin: 20px auto;
            max-width: 600px;
        }
    </style>
</head>
<body>
    <!-- Column container for GUI windows -->
    <div class="column-container">
        <!-- Google Search 1 GUI window -->
        <div class="search-bar">
            <form action="https://www.google.com/search" method="GET" target="_blank">
                <input type="text" name="q" placeholder="Search Google...">
                <button type="submit" class="search-btn">Google Search 1</button>
            </form>
        </div>

        <!-- Google Search 2 GUI window -->
        <div class="search-bar">
            <form action="https://www.google.com/search" method="GET" target="_blank">
                <input type="text" name="q" placeholder="Search Google...">
                <button type="submit" class="search-btn">Google Search 2</button>
            </form>
        </div>
        
        <!-- Add more search buttons -->
        <!-- Example: -->
        <!-- Google Search 3 -->
        <div class="search-bar">
            <form action="https://www.google.com/search" method="GET" target="_blank">
                <input type="text" name="q" placeholder="Search Google...">
                <button type="submit" class="search-btn">Google Search 3</button>
            </form>
        </div>

        <!-- Add more search buttons as needed -->

        <!-- Master Search Button -->
        <div class="search-bar">
            <form id="masterSearchForm" method="GET" target="_blank">
                <input type="text" name="q" placeholder="Search All">
                <button type="submit" class="search-btn">Master Search</button>
            </form>
        </div>
    </div>

    <!-- Column container for GUI windows -->
    <div class="column-container">
        <!-- shortcuts 1 GUI window -->
        <div class="shortcuts">
            <h2>Google Chrome Shortcuts</h2>
            <ul>
                <li><strong>Ctrl + N:</strong> Open a new window</li>
                <li><strong>Ctrl + T:</strong> Open a new tab</li>
                <li><strong>Ctrl + Shift + T:</strong> Reopen the last closed tab</li>
                <!-- Add more shortcuts as needed -->
            </ul>
        </div>

        <!-- shortcuts 2 GUI window -->
        <div class="shortcuts">
            <h2>Google Chrome Shortcuts</h2>
            <ul>
                <li><strong>Ctrl + W:</strong> Close the current tab</li>
                <li><strong>Ctrl + Shift + N:</strong> Open a new incognito window</li>
                <li><strong>Ctrl + D:</strong> Bookmark the current page</li>
                <!-- Add more shortcuts as needed -->
            </ul>
        </div>
        
        <!-- Add more shortcuts windows -->
        <!-- Example: -->
        <!-- shortcuts 3 GUI window -->
        <div class="shortcuts">
            <h2>Google Chrome Shortcuts</h2>
            <ul>
                <li><strong>Ctrl + H:</strong> Open history page</li>
                <li><strong>Ctrl + P:</strong> Print the current page</li>
                <li><strong>Ctrl + L:</strong> Focus on the address bar</li>
                <!-- Add more shortcuts as needed -->
            </ul>
        </div>

        <!-- Add more shortcuts windows as needed -->

    </div>
    
    <script>
        // JavaScript code can be added here if needed

        // Master Search Form Submission
        const masterSearchForm = document.getElementById('masterSearchForm');
        masterSearchForm.addEventListener('submit', (event) => {
            event.preventDefault();
            const searchQuery = masterSearchForm.querySelector('input[name="q"]').value;
            
            // Define URLs for individual search engines
            const googleSearchURL = \`https://www.google.com/search?q=\${encodeURIComponent(searchQuery)}\`;
            
            // Open search results in new tabs
            window.open(googleSearchURL, '_blank');
        });
    </script>
</body>
</html>
`;

// Create a new Drafts draft
const draft = new Draft();
draft.content = htmlContent;

// Set the syntax highlighting for the draft
draft.languageGrammar = 'HTML';

// Save the draft and open it in the editor
draft.update();
editor.load(draft);