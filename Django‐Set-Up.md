
<html>
<body>
<!--StartFragment--><html><head></head><body><p>Sure! Here’s a <strong>clean, well-formatted version</strong> you can copy directly into your wiki — perfect for documentation or teaching notes.</p>
<hr>
<h1>🐍 Python and Django Setup Guide</h1>
<h2>🧱 Python and Virtual Environment Setup</h2>
<h3><strong>1. Update pip</strong></h3>
<pre><code class="language-bash">python -m pip install -U pip
</code></pre>
<ul>
<li>
<p><strong>python</strong> → Runs the Python interpreter.</p>
</li>
<li>
<p><strong>-m</strong> → Runs a module as a script.</p>
</li>
<li>
<p><strong>pip</strong> → Python’s package installer (used to install libraries).</p>
</li>
<li>
<p><strong>install -U pip</strong> → Installs or upgrades pip itself to the latest version.</p>
</li>
</ul>
<p>🟢 <strong>Purpose:</strong> Ensures you have the latest version of pip to avoid installation issues.</p>
<hr>
<h3><strong>2. Create a Virtual Environment</strong></h3>
<pre><code class="language-bash">python -m venv env_project
</code></pre>
<ul>
<li>
<p><strong>venv</strong> → Virtual environment module in Python.</p>
</li>
<li>
<p><strong>env_project</strong> → The name of your environment folder (you can change it).</p>
</li>
</ul>
<p>🟢 <strong>Purpose:</strong> Creates an isolated environment where all dependencies for your Django project are stored separately from your global Python setup.</p>
<hr>
<h3><strong>3. Activate the Virtual Environment</strong></h3>
<pre><code class="language-bash">env_project\Scripts\activate
</code></pre>
<ul>
<li>
<p><strong>Scripts\activate</strong> → Activates the virtual environment on Windows.</p>
</li>
<li>
<p>Once activated, your terminal prompt changes to <code inline="">(env_project)</code>, meaning you are now inside the environment.</p>
</li>
</ul>
<p>🟢 <strong>Purpose:</strong> Ensures that any packages you install using pip will stay inside this environment only.</p>
<hr>
<h3><strong>4. Install Django</strong></h3>
<pre><code class="language-bash">pip install django
</code></pre>
<ul>
<li>
<p><strong>pip</strong> → Installer tool for Python packages.</p>
</li>
<li>
<p><strong>install django</strong> → Downloads and installs the Django framework from the Python Package Index (PyPI).</p>
</li>
</ul>
<p>🟢 <strong>Purpose:</strong> Installs Django inside your virtual environment so you can start building web applications.</p>
<hr>
<h2>🌐 Django Setup and Project Creation</h2>
<h3><strong>Step 1: Start a New Django Project</strong></h3>
<pre><code class="language-bash">django-admin startproject django_project
</code></pre>
<ul>
<li>
<p><strong>django-admin</strong> → A command-line tool automatically installed with Django.</p>
</li>
<li>
<p><strong>startproject</strong> → Creates a new Django project.</p>
</li>
<li>
<p><strong>django_project</strong> → The name of your new project (you can change it).</p>
</li>
</ul>
<p>🟢 <strong>Purpose:</strong> Creates the basic folder structure and configuration files for your Django project.</p>
<p><strong>Generated Folder Structure:</strong></p>
<pre><code>django_project/
│
├── django_project/     # Contains project settings and URLs
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
└── manage.py           # Command-line utility for managing the project
</code></pre>
<hr>
<h3><strong>Step 2: Navigate to the Project Directory</strong></h3>
<pre><code class="language-bash">cd django_project
</code></pre>
<ul>
<li>
<p><strong>cd</strong> → Change directory.</p>
</li>
<li>
<p><strong>django_project</strong> → The folder you just created.</p>
</li>
</ul>
<p>🟢 <strong>Purpose:</strong> Moves you inside the project directory so you can run Django commands like <code inline="">runserver</code>.</p>
<hr>
<h3><strong>Step 3: Start the Development Server</strong></h3>
<pre><code class="language-bash">python manage.py runserver
</code></pre>
<ul>
<li>
<p><strong>python</strong> → Runs the Python interpreter.</p>
</li>
<li>
<p><strong>manage.py</strong> → A script Django provides to manage your project.</p>
</li>
<li>
<p><strong>runserver</strong> → Starts Django’s built-in development web server.</p>
</li>
</ul>
<p>🟢 <strong>Purpose:</strong> Launches the development server so you can test your site locally.</p>
<p>When the server starts, you’ll see:</p>
<pre><code>Starting development server at http://127.0.0.1:8000/
</code></pre>
<p>Open that URL in your browser to view the <strong>Django Welcome Page</strong> 🎉<br>
This confirms your Django project is working correctly.</p>
<hr>
<h2>✅ Summary</h2>

Step | Command | Description
-- | -- | --
1 | python -m pip install -U pip | Updates pip (Python package installer)
2 | python -m venv env_project | Creates isolated virtual environment
3 | env_project\Scripts\activate | Activates the virtual environment
4 | pip install django | Installs Django framework
5 | django-admin startproject django_project | Creates a new Django project
6 | cd django_project | Moves into the Django project folder
7 | python manage.py runserver | Starts the local development server


<hr>
<p>Would you like me to format this version for <strong>Markdown-style wiki (e.g., GitHub or Notion)</strong> or <strong>plain-text wiki (like MediaWiki or DokuWiki)</strong>?<br>
I can adapt the syntax for your specific platform.</p></body></html><!--EndFragment-->
</body>
</html>