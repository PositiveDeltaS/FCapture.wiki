# Table of Contents
* [Git Basics, Where to Start](git-basics-where-to-start)
* [Before Your First Commit](Before-Your-First-Commit)  
   * [Cloning the Repository](Cloning-the-Repository)  
   * [User Settings, Name and Email](User-Settings-Name-and-Email)
* [Work flow](Work-flow)
* [Commits](Commits)
   * [The Commit Philosophy](The-Commit-Philosophy)
   * [Formatting](Formatting)
* [Branching](Branching)

<h1><a id="user-content-git-basics-where-to-start" class="anchor" href="#git-basics-where-to-start" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Git Basics, Where to Start</h1>
<p>This is a pretty good rundown of the basic Git workflow for managing the repository on your side.
I'd recommend creating a branch and experimenting with pushing and pulling, or even in a separate
repository before making commits here.</p>
<p><a href="https://blog.algolia.com/master-git-rebase/" rel="nofollow">https://blog.algolia.com/master-git-rebase/</a></p>
<p>The official Git documentation:</p>
<p><a href="https://git-scm.com/book/en/v2/" rel="nofollow">https://git-scm.com/book/en/v2/</a></p>
<p>A guide from Github</p>
<p><a href="https://guides.github.com/introduction/flow/">https://guides.github.com/introduction/flow/</a></p>
<h1>
<a id="user-content-before-your-first-commit" class="anchor" href="#before-your-first-commit" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Before Your First Commit</h1>
<h2>
<a id="user-content-cloning-the-repository" class="anchor" href="#cloning-the-repository" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Cloning the Repository</h2>
<p>To clone this repository simply do</p>
<pre><code>git clone git@github.com:CS300-A-Team/Frupal.git
</code></pre>
<p>This will create a new directory called <code>Frupal</code> and pull the code into it.</p>
<p>If you get an SSH error, it may be  that you do not have SSH keys setup with Github yet. If this is
the case you can also use Https:</p>
<pre><code>git clone https://github.com/CS300-A-Team/Frupal.git
</code></pre>
<p>From here it may be good to setup a branch to work on that you can push to and publish
for others to see your work while not committing to the master branch. The idea is that
the master branch should be deployable at any time, in other words, don't break master.</p>
<h2>
<a id="user-content-user-settings-name-and-email" class="anchor" href="#user-settings-name-and-email" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>User Settings, Name and Email</h2>
<p>Before committing for the first time your email address should be set to your
schools email address.</p>
<pre><code>git config user.email "email@pdx.edu"
git config user.email
</code></pre>
<p>The second line confirms that you have set your email. This will be used when you sign your
commits.</p>
<p>Similarly your name should also be set as your real name.</p>
<pre><code>git config user.name "My Name"
git config user.name
</code></pre>
<p>To set these globally add the <code>--global</code> flag to the above commands.</p>
<pre><code>git config --global user.email "email@pdx.edu"
git config --global user.name "My Name"
</code></pre>
<p>Global settings are the default if your repository settings are not
set. You may not wish this default to be your schools email if you
are also committing to other open source projects.</p>
<h1>
<a id="user-content-work-flow" class="anchor" href="#work-flow" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Work flow</h1>
<p>How the work flow goes</p>
<ol>
<li>Clone this repository</li>
<li>Create a branch</li>
<li>Push branch to this repository</li>
<li>Do work on your branch</li>
<li>Push changes to branch to the repository</li>
<li>Submit a merge request</li>
<li>Wait for code to be reviewed, then merged</li>
</ol>
<p>The master branch is locked down, this should only have completed work merged into it.</p>
<p>Branches should be named something that is descriptive, such as, <code>character_model</code>,
or <code>game_controller_endofgame</code>. These names let us know what feature is being worked on.
People can choose to test code by checking out a different branch, or creating a new branch
in which they pull in multiple branches of work to see how things work together.</p>
<p>Once a feature is complete, then push the completed work to the remote repository and
create a new pull request. This will trigger a code review where at least one other person
must review the code and give their okay before merging the changes into master.</p>
<h1>
<a id="user-content-commits" class="anchor" href="#commits" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Commits</h1>
<h2>
<a id="user-content-the-commit-philosophy" class="anchor" href="#the-commit-philosophy" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>The Commit Philosophy</h2>
<p>A good commit should fix or implement only one thing. This allows for easy root causing of bugs, and possibly
reverting the bad commit. This also allows others to see your progress as you go along, and when multiple
people are working together on a feature they won't get surprised by a commit that changes everything. This
will also save yourself headaches when you go to sync with other changes as others may have changed files you
are working on too, and avoid having to resolve a lot of merge conflicts.</p>
<p>Another benefit is it makes it clear what each code change was intended to do. Rather than a commit that says
<code>fixed everything</code>, you get messages of <code>fixed divide by zero</code>, <code>fixed character dying when going up two squares in a row</code>, and it is clear that these are not related issues, and the code changes in the file are only related to
the issue at hand. This also helps with code review so the reviewer can understand what your fix is and what it
is fixing.</p>
<h2>
<a id="user-content-formatting" class="anchor" href="#formatting" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Formatting</h2>
<p>For committing code, please use a well formatted git commit message.</p>
<pre><code>git add myfile
git commit -s
</code></pre>
<p>This will bring up your default text editor. The first line is the title, this should be short and explain what the code is fixing or implementing.
The next line is blank, that creates a new paragraph.
The third line begins the summary, this is where you can explain the details on how you implemented the feature.</p>
<pre><code>Added New Awesome Feature

Implemented this feature using this cool architecture. I had to 
disable the ability to do this other awesome thing for now as it 
breaks something else, but that awesome thing isn't needed.

Signed-off by Author &lt;authorsemail@domain.com&gt;
</code></pre>
<p>After committing one or more changes, push them to your remote repository on GitHub:</p>
<p><code>git push</code></p>
<h1>
<a id="user-content-branching" class="anchor" href="#branching" aria-hidden="true"><svg class="octicon octicon-link" viewbox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>Branching</h1>
<p>Branching is at the heart of the workflow. Often you may hear these called feature branches, which is an apt name, but longer to type on the command line. Branching allows you to do work on a feature without changing the
current master branch. Others can see your work, contribute to the feature, and review code before merging to master. This helps to keep the master branch clean and deployable at any time.</p>
<p>You can also create branches to work on if you want to work on two separate features.</p>
<pre><code>git branch mynewfeature
git checkout mynewfeature
</code></pre>
<p>Any changes you make will be on this branch. To switch back to the master branch:</p>
<pre><code>git checkout master
</code></pre>
<p>Your changes will still be on <code>mynewfeature</code>, and you can pull the master branch to keep it synced with
everyone else.</p>
<p>To keep your branch synced up with your master you'll have to rebase your branch after every sync with the master:</p>
<pre><code>git checkout master
git pull
git checkout mynewfeature
git rebase master
</code></pre>
<p>To push the new branch to the remote repository for the first time:</p>
<pre><code>git push -u origin
</code></pre>
<p>After doing this the first time the tracking is set up so subsequent pushes can follow the normal flow.</p>