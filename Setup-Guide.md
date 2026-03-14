<html><body>
<!--StartFragment--><html><head></head><body><h1>Setup Guide</h1>
<h2>Tourist Tome — Local Development Setup</h2>
<hr>
<p><strong>📋 Project</strong> — <a>Home</a> · <a>Project Charter</a> · <a>Assignment Specification</a>
<strong>📐 Planning</strong> — <a>Project Planning</a> · <a>Requirements Gathering</a>
<strong>🎨 Design</strong> — <a>Design Document</a> · <a>Database Design</a> · <a>Architecture</a> · <a>UI Design</a>
<strong>⚙️ Backend</strong> — <a>API Contract</a> · <a>Role Views Spec</a>
<strong>🚀 Dev</strong> — <a>Setup Guide</a> · <a>Contributing</a></p>
<hr>
<h2>Prerequisites</h2>
<p>Make sure you have all of these installed before starting:</p>

Tool | Version | Download
-- | -- | --
Node.js | v20+ | nodejs.org
MySQL | v8.0+ | mysql.com
Git | Latest | git-scm.com
npm | v10+ | comes with Node


<hr>
<h2>Testing Endpoints</h2>
<p>Import the Postman collection from <code>/postman/</code> and use these demo accounts:</p>
<pre><code>Admin:    admin@touristtome.bz    / admin123
Operator: operator@touristtome.bz / operator123
Tourist:  tourist@touristtome.bz  / tourist123
</code></pre>
<p>Test the auth flow:</p>
<pre><code>POST http://localhost:3000/api/auth/login
Body: { "email": "tourist@touristtome.bz", "password": "tourist123" }
</code></pre>
<p>Copy the token from the response and add it to your Postman headers:</p>
<pre><code>Authorization: Bearer &lt;token&gt;
</code></pre>
<hr>
<h2>Connecting WebStorm to the Database</h2>
<ol>
<li>Open <strong>Database</strong> panel — <code>View → Tool Windows → Database</code></li>
<li>Click <strong>+</strong> → Data Source → MySQL</li>
<li>Fill in:
<pre><code>Host:     localhostPort:     3306Database: touristtomeUser:     rootPassword: yourpassword
</code></pre></li>
<li>Click <strong>Download missing driver files</strong> if prompted</li>
<li>Click <strong>Test Connection</strong> — should say Successful</li>
</ol>
<hr>
<h2>Common Issues</h2>
<p><strong><code>Cannot find module 'dotenv'</code> or similar</strong></p>
<pre><code class="language-bash">npm install
</code></pre>
<p><strong><code>Communications link failure</code> in WebStorm</strong>
MySQL isn't running. Start it:</p>
<pre><code class="language-bash"># Windows
net start mysql
</code></pre>
<p><strong><code>Access denied for user</code></strong>
Wrong password in <code>.env</code>. Double check <code>DB_PASS</code> matches your MySQL root password.</p>
<p><strong><code>Unknown database touristtome</code></strong>
Database wasn't created. Run:</p>
<pre><code class="language-bash">mysql -u root -p -e "CREATE DATABASE touristtome;"
mysql -u root -p touristtome &lt; database/schema.sql
</code></pre>
<p><strong>TypeScript errors in WebStorm</strong>
Make sure <code>tsconfig.json</code> exists in the project root. If WebStorm still complains:
<code>File → Invalidate Caches → Invalidate and Restart</code></p>
<p><strong>Port 3000 already in use</strong>
Something else is running on 3000. Either kill it or change <code>PORT</code> in your <code>.env</code> to <code>3001</code>.</p></body></html><!--EndFragment-->
</body>
</html>