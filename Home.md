<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Core Python Topics</title>
    <style>
body {
    font-family: 'Arial', sans-serif;
    margin: 0;
    padding: 0;
    background: linear-gradient(to right, #f8cdda, #1d2b64);
    color: #333;
}

/* Container */
.container {
    width: 90%;
    margin: 0 auto;
}

/* Header */
header {
    background-color: #1d2b64;
    color: #fff;
    padding: 20px 0;
    text-align: center;
}

header h1 {
    margin: 0;
    font-size: 2.5em;
}

/* Layout */
.layout {
    display: flex;
}

/* Sidebar */
.sidebar {
    width: 250px;
    background-color: #1d2b64;
    color: #fff;
    padding: 20px;
    box-shadow: 2px 0 5px rgba(0, 0, 0, 0.1);
    height: calc(100vh - 80px); /* Adjust height considering the header */
    overflow-y: auto;
}

.nav-buttons {
    display: flex;
    flex-direction: column;
}

.nav-buttons a {
    display: block;
    background-color: #f36f6f;
    color: #fff;
    padding: 10px;
    margin-bottom: 10px;
    text-decoration: none;
    border-radius: 5px;
    font-weight: bold;
    transition: background-color 0.3s, transform 0.3s;
}

.nav-buttons a:hover {
    background-color: #ff7e5f;
    transform: scale(1.05);
}

/* Main Content */
.content {
    flex: 1;
    padding: 20px;
    background-color: #fff;
    border-radius: 8px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.section-content {
    display: none;
}

.section-content h2 {
    color: #1d2b64;
}

.section-content h3 {
    color: #f36f6f;
}

/* Footer */
footer {
    background-color: #1d2b64;
    color: #fff;
    text-align: center;
    padding: 10px 0;
    position: relative;
    bottom: 0;
    width: 100%;
}

footer p {
    margin: 0;
}

/* Responsive Design */
@media (max-width: 768px) {
    .layout {
        flex-direction: column;
    }

    .sidebar {
        width: 100%;
        height: auto;
        box-shadow: none;
    }
}
</style>
</head>
<body>
    <header>
        <div class="container">
            <h1>Core Python Topics</h1>
        </div>
    </header>
    <div class="layout">
        <nav class="sidebar">
            <div class="nav-buttons">
                <a href="#basic-concepts" onclick="showContent('basic-concepts')">Basic Concepts</a>
                <a href="#data-types" onclick="showContent('data-types')">Data Types</a>
                <a href="#operators" onclick="showContent('operators')">Operators</a>
                <a href="#control-flow" onclick="showContent('control-flow')">Control Flow</a>
                <a href="#functions" onclick="showContent('functions')">Functions</a>
                <a href="#modules-packages" onclick="showContent('modules-packages')">Modules & Packages</a>
                <a href="#exception-handling" onclick="showContent('exception-handling')">Exception Handling</a>
                <a href="#file-handling" onclick="showContent('file-handling')">File Handling</a>
                <a href="#data-structures" onclick="showContent('data-structures')">Data Structures</a>
                <a href="#oop" onclick="showContent('oop')">OOP</a>
                <a href="#iterators-generators" onclick="showContent('iterators-generators')">Iterators & Generators</a>
                <a href="#regex" onclick="showContent('regex')">Regular Expressions</a>
                <a href="#lambda-functional" onclick="showContent('lambda-functional')">Lambda & Functional</a>
                <a href="#concurrency-parallelism" onclick="showContent('concurrency-parallelism')">Concurrency & Parallelism</a>
                <a href="#networking-web" onclick="showContent('networking-web')">Networking & Web</a>
                <a href="#database-access" onclick="showContent('database-access')">Database Access</a>
                <a href="#testing-debugging" onclick="showContent('testing-debugging')">Testing & Debugging</a>
                <a href="#python-3" onclick="showContent('python-3')">Python 3 Features</a>
                <a href="#best-practices" onclick="showContent('best-practices')">Best Practices</a>
            </div>
        </nav>
        <main class="content">
            <section id="basic-concepts" class="section-content">
                <h2>Basic Concepts</h2>
                <h3>Introduction to Python</h3>
                <p>History, features, and Python versions.</p>
                <h3>Syntax and Semantics</h3>
                <p>Basic syntax rules and conventions.</p>
                <h3>Comments</h3>
                <p>Single-line and multi-line comments.</p>
            </section>
            <!-- Repeat for other sections -->
        </main>
    </div>
    <footer>
        <div class="container">
            <p>&copy; 2024 Core Python Topics. All rights reserved.</p>
        </div>
    </footer>
    <script>
        function showContent(id) {
            document.querySelectorAll('.section-content').forEach(section => {
                section.style.display = 'none';
            });
            document.getElementById(id).style.display = 'block';
        }

        // Show the first section by default
        showContent('basic-concepts');
    </script>
</body>
</html>