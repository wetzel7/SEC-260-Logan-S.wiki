## Creating a simple web page for your Apache installation:

1. sudo vi /var/www/html/index.html to navigate to the index and use vi to create the file called index.html

2. Edit index.html using the following guidelines, adding a title and body to the webpage

<pre lang="&lt;!DOCTYPE" class="notranslate"><code>&lt;html&gt;
&lt;head&gt;
    &lt;title&gt;Welcome&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;h1&gt;This is your webpage!&lt;/h1&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre>

3. Use escape to exit insert mode and :wq to write quit the document

4. Using lynx or any other web browser navigate to http://Your_IP_Here to see your webpage