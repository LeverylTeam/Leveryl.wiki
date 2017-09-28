<p><details><summary>Sync your local Repository to the remote one</summary>
<code>
git fetch origin && git reset --hard origin
</code>
</details></p>

<p><details><summary>Revert the last commit (only one commit)</summary> 
<code>
git revert HEAD
</code>
</details></p>

<p><details><summary>Revert multiple commits</summary> 
Example: <br />
&nbsp;&nbsp;&nbsp;&nbsp;Reverting Commits after 45f4085
<br /><code>
git reset --hard 45f4085 && git reset --soft @{1} && git commit -m "Revert"
</code>
</details></p>

<p><details><summary>Sync <code>foo</code> branch to <code>master</code></summary>
<code>
git rebase master foo && git push origin foo
</code>
</details></p>