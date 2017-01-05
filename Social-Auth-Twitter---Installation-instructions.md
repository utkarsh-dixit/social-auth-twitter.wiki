<p>Social Auth Twitter module depends on TwitterOAuth library and uses Composer to download it. Composer can automatically download the correct version of the library for you.</p>

<h2>Overview of installation steps</h2>

<p><em>If you want to enable more than one implementer of <a href="https://www.drupal.org/project/social_Auth">Social Auth</a> and/or <a href="https://www.drupal.org/project/social_auth">Social Auth</a>, download them all first before running <code class="language-php">composer drupal-update</code>, so you will do it only once</em></p>

<ol>
	<li>Step 1: Create an app and get credentials from <a href="https://apps.twitter.com/">https://apps.twitter.com/</a></li>
	<li>Step 2: Download Social Auth Twitter to the /modules directory of your Drupal installation but do NOT enable the module yet.</li>
	<li>Step 3: Download and initialize Composer Manager to the /modules directory.</li>
	<li>Step 4: Let Composer download TwitterOAuth library for you.</li>
	<li>Step 5: Enable Social Auth Twitter module and configure it</li>
</ol>

<h2>Step 1: Create a Twitter App</h2>

<ul>
	<li>Create a new app on <a href="https://apps.twitter.com/">https://apps.twitter.com</a></li>
	<li>You do not need to specify a valid callback url as Twitter does not check if this value is matched in the request. Just make sure it is not a local url, like <em>localhost</em></li>
</ul>

<h2>Step 2: Download Social Auth Twitter but do NOT enable it yet</h2>

<p>It is highly recommended to use drush to download and install the module</p>

<p><em>If you want to enable more than one implementer of <a href="https://www.drupal.org/project/social_Auth">Social Auth</a> or <a href="https://www.drupal.org/project/social_auth">Social Auth</a> such as Social Auth Google, download them all before going to the next step, so you will do the following only once</em></p>

<ul>
	<li>Download Social Auth Twitter module normally to the /modules directory of your Drupal installation. Remember to download the dependencies: <a href="https://www.drupal.org/project/social_Auth">Social Auth</a>, <a href="https://www.drupal.org/project/social_api">Social API</a></li>
	<li>This module comes with a file <code class="language-php">social_auth_twitter/composer.json</code>. This file contains the dependency to Abraham TwitterOAuth library. Thus, Composer will know to download the SDK library in the next step.</li>
</ul>

<h2>Step 3: Download and initialize Composer Manager</h2>

<h3>What is Composer?</h3>

<p><a href="https://getcomposer.org/">Composer</a> is an application-level package manager for the PHP programming language that provides a standard format for managing dependencies of PHP software and required libraries. Drupal 8 core has multiple dependencies for different libraries and D8 core uses Composer to to handle these dependencies.</p>

<p>In short, our module tells Composer that Social Auth Twitter requires TwitterOAuth library. Composer then downloads it automatically from <a href="https://packagist.org">Packagist.org</a>, the default Composer package repository, and places the library to the /core/vendor directory where all other external libraries can be found.</p>

<h3>Install and initialize Composer Manager</h3>

<p>We will use <a href="/project/composer_manager">Composer Manager</a> module that will allow contributed modules such as Social Auth Twitter to require 3rd party libraries via Composer.</p>

<p><strong>Step 3.1:</strong> Download and enable <a href="/project/composer_manager">Composer Manager</a> module.</p>

<p><strong>Step 3.2:</strong> Initialize Composer Manager</p>

<p>On command line of your server</p>

<ul>
	<li>Go to <code class="language-php">composer_manager/scripts</code> directory</li>
	<li>Execute the init.php script with a command <code class="language-php">php init.php</code></li>
	<li>You should get a message <em>Composer Manager has been successfully initialized.</em></li>
</ul>

<h2>Step 4: Let Composer download TwitterOAuth library for you</h2>

<p>Now that we have Composer Manager initialized, we are ready to actually download the TwitterOAuth library with Composer.</p>

<p>On command line of your server:</p>

<ul>
	<li>Go to the root directory of your Drupal installation</li>
	<li>Execute the command <code class="language-php">composer drupal-update</code></li>
</ul>

<p>Composer is now aware of the requirement and will automatically download the latest version of the required library. You can verify the result by checking that TwitterOAuth is downloaded to <code class="language-php">/vendor/abraham</code> directory.</p>

<h2>Step 5: Enable and configure Social Auth Twitter module</h2>

<p>Now that Composer has downloaded the TwitterOAuth library, you can enable Social Auth Twitter module.</p>

<ul>
	<li>The module settings can be configured on <em>/admin/config/social-api/social-auth/twitter</em></li>
	<li>Add your Consumer Key and Consumer Secret (from step 1) to the module settings</li>
	<li>You probably also want to check your Drupal account settings at <em>/admin/config/people/accounts</em> and provide permission for specified roles to autotweet</li>
	<li>Now you can add Reaction Rules, specifying the event and the conditions. Then, you can add the action <em>Tweet</em> and add the status text value. For example, putting the value <em>"node.title.value" </em>in the Action:Tweet Tweet Content Data Selector for a rule that fires when new content is created (<em>rules_entity_insert:node</em>) would tweet the title of the new node when it is created.</li>
</ul>

<h2>Support requests</h2>

<ul>
	<li>Before Authing a support request, carefully read the installation instructions provided on this page and do the setup in this order.</li>
	<li>Once you have done this, you can Auth a support request at module issue queue. Support requests to the issue queue, please, not to the comments on this documentation page.</li>
	<li>When Authing a support request, please inform if you were able to see any errors in Recent log entries.</li>
</ul>