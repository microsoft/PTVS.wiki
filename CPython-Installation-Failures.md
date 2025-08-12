<html><head></head><body><h1>FAQ: “CPython failed to install” when adding the Python (PTVS) workload in Visual Studio</h1>
<p><strong>TL;DR</strong><br>
When you add the Python workload, Visual Studio can (optionally) install a specific CPython build (e.g., <code inline="">CPython3.Exe.x64 3.7.8</code>). If that installer fails, you’ll see lines like:</p>
<pre><code>PackageId:CPython3.Exe.x64; PackageAction:Install; PackageVersion:3.x.y; ReturnCode:1638;
</code></pre>
<p>These failures come from the <strong>CPython</strong> installer (python.org), not from PTVS itself. You don’t need <em>that</em> exact Python to use PTVS—<strong>you can install any supported Python yourself</strong> and point Visual Studio at it, or uncheck the CPython component entirely.</p>
<hr>
<h2>What’s happening?</h2>
<ul>
<li>
<p>The Python workload includes an <strong>optional</strong> “Python X (64-bit)” component that invokes the official CPython Windows installer (an <code inline="">.exe</code> that chains MSIs).</p>
</li>
<li>
<p>If the CPython installer returns a non-zero exit code, the Visual Studio Installer surfaces it as <code inline="">ReturnCode:&lt;number&gt;</code> in the log.</p>
</li>
<li>
<p>Common reasons include: a different Python is already installed, another install is in progress, permission/policy blocks, a corrupted package, or a reboot is pending.</p>
</li>
</ul>
<hr>
<h2>Quick ways to get unblocked</h2>
<ol>
<li>
<p><strong>Skip the bundled CPython and use your own Python.</strong></p>
<ul>
<li>
<p>Visual Studio Installer → <em>Modify</em> → <strong>uncheck</strong> the CPython component under the Python workload (or Individual components).</p>
</li>
<li>
<p>Install Python yourself (python.org, Anaconda/Miniconda, etc.).</p>
</li>
<li>
<p>In Visual Studio: <strong>View → Other Windows → Python Environments → Add Environment → Existing</strong> and browse to your <code inline="">python.exe</code>.</p>
</li>
</ul>
</li>
<li>
<p><strong>If you want the bundled CPython, clear the blockers and retry:</strong></p>
<ul>
<li>
<p>Reboot (clears “another installation in progress” and pending-reboot issues).</p>
</li>
<li>
<p>Close other installers/updates (including Windows Update).</p>
</li>
<li>
<p>Ensure you have admin rights if installing <strong>for all users</strong> (to <em>Program Files</em>).</p>
</li>
<li>
<p>Temporarily disable security software that blocks MSI installs (if permitted by policy).</p>
</li>
<li>
<p>Make sure the package cache/download isn’t corrupted; choose <em>Repair</em> in the Visual Studio Installer if necessary.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>Common return codes, what they mean, and how to fix</h2>

ReturnCode | What it usually means (plain English) | Typical reasons | What to try
-- | -- | -- | --
0 | Success | — | —
3010 | Success, reboot required | Installer needs a restart to finish | Reboot, then retry the VS install step if needed
1602 | User canceled | You (or policy) stopped the install | Re-run and let it complete
1603 | Fatal error during installation | Locked files, AV block, insufficient rights, path issues, pending reboot | Reboot; run as admin; ensure free disk space; disable AV temporarily; run the CPython installer interactively to see its UI/error
1618 | Another installation is already in progress | Windows Installer is busy (Windows Update, Office, another VS instance) | Wait for the other install to finish; reboot if unsure
1619 | Could not open installation package | Corrupt or missing package; network/layout cache issue | Repair the VS Installer; ensure connectivity; refresh offline layout if you’re using one
1620 | Invalid installation package | Damaged download or wrong architecture | Repair/reacquire packages; verify you’re on a supported OS/arch
1638 / 0x80070666 | Another version of this product is already installed | You already have the same major/minor CPython with the same product code (e.g., Python 3.7 x64) | Either uninstall the existing Python of that line, upgrade/downgrade manually to the requested version, or skip the bundled CPython and point PTVS to your existing Python
1639 | Invalid command line | Unexpected install flags | Rare in VS scenario—retry; if it persists, skip bundled CPython and install manually
1925 | Insufficient privileges | Installing “for all users” without admin | Run elevated or choose per-user install when running CPython interactively
0x80070005 | Access denied | Permissions, AppLocker/SRP, Controlled Folder Access | Install as admin; adjust policy or install per-user; choose a writable location
2502 / 2503 | Internal MSI errors writing temp/cache | TEMP permissions, AV interference | Fix %TEMP% permissions; clear TEMP; disable AV temporarily; reboot


<blockquote>
<p><strong>Note:</strong> The CPython bootstrapper may map MSI errors to HRESULTs (e.g., <code inline="">0x80070643</code> ≈ MSI <strong>1603</strong>). Treat them per the table.</p>
</blockquote>
<hr>
<h2>Typical scenarios &amp; mitigations</h2>
<ul>
<li>
<p><strong>“I already have Python installed.”</strong><br>
Great—<strong>uncheck the CPython component</strong> in the VS Installer and keep your existing install. Add it in <strong>Python Environments</strong> in VS.</p>
</li>
<li>
<p><strong>“ReturnCode 1638 / 0x80070666.”</strong><br>
You already have that CPython <em>product line</em> (same major/minor and architecture). Either uninstall the existing one, install the <strong>exact</strong> version VS requested, or <strong>skip</strong> the bundled CPython and use your own.</p>
</li>
<li>
<p><strong>“ReturnCode 1618.”</strong><br>
Another installer is running. Close other installers, wait for Windows Update to finish, or reboot, then retry.</p>
</li>
<li>
<p><strong>“ReturnCode 1603.”</strong><br>
Generic fatal error. Reboot first. Then run the <strong>standalone CPython installer interactively</strong> (download the same version/arch) so you can see any prompts/errors (UAC, path, feature selection). If it succeeds, rerun VS with the CPython component <strong>unchecked</strong> (since Python is now present).</p>
</li>
<li>
<p><strong>Corporate/locked-down machines.</strong><br>
Group Policy/AppLocker or EDR may block MSI installs to <em>Program Files</em>. Install <strong>per-user</strong> (no admin) by running the CPython installer yourself and choosing “Just for me,” or work with IT to allow the package. Otherwise, skip the bundled CPython.</p>
</li>
<li>
<p><strong>Offline layout or corrupted cache.</strong><br>
If you install VS from an offline layout or a stale cache, CPython packages may be missing or corrupt (<code inline="">1619/1620</code>). Refresh the layout or choose <em>Repair</em> in Visual Studio Installer.</p>
</li>
</ul>
<hr>
<h2>Do I need the exact CPython version Visual Studio tries to install?</h2>
<p>No. PTVS works with a range of <strong>Python 3.x</strong> versions. You can install a <strong>newer</strong> Python (e.g., 3.11/3.12), point VS to it, and skip the older bundled one.</p>
<hr>
<h2>How do I point Visual Studio at an existing Python?</h2>
<ol>
<li>
<p><strong>View → Other Windows → Python Environments</strong></p>
</li>
<li>
<p><strong>Add Environment → Existing</strong></p>
</li>
<li>
<p>Browse to your <code inline="">python.exe</code> (e.g., <code inline="">C:\Users\&lt;you&gt;\AppData\Local\Programs\Python\Python312\python.exe</code> or your conda env).</p>
</li>
<li>
<p>Let VS discover packages and interpreters.</p>
</li>
</ol>
<hr>
<h2>When should I file an issue against PTVS?</h2>
<ul>
<li>
<p>If Visual Studio <strong>misreports</strong> the error (e.g., no return code, or the UI indicates success but Python isn’t installed), or if the <strong>Python Environments</strong> window fails to detect a valid Python you’ve installed—file it against PTVS with your <strong>VS setup logs</strong>.</p>
</li>
</ul>
<h2>When should I file an issue against CPython (python.org installer)?</h2>
<ul>
<li>
<p>If running the <strong>standalone CPython installer</strong> (outside VS) <strong>fails in the same way</strong>. Include the installer version, architecture, Windows version, and the <strong>installer log</strong> (run interactively or with logging enabled), plus any error dialogs.</p>
</li>
</ul>
<hr>
<h2>Collecting useful logs</h2>
<ul>
<li>
<p>In <strong>Visual Studio Installer</strong>: after a failure, choose <strong>More → View Log</strong> for the operation and look for the <code inline="">CPython3.Exe.x64</code> entry and its <code inline="">ReturnCode</code>.</p>
</li>
<li>
<p>When testing outside VS, run the CPython installer <strong>interactively</strong> so you can capture any prompts or error text. (If you use MSI directly, you can enable verbose logging with <code inline="">msiexec /i &lt;package.msi&gt; /L*V c:\temp\py.log</code>.)</p>
</li>
</ul>
<hr>
<h2>Best practices to avoid these failures</h2>
<ul>
<li>
<p>Install Python <strong>before</strong> adding the VS workload (so VS doesn’t try to add its own).</p>
</li>
<li>
<p>Prefer <strong>per-user</strong> installs if you don’t have admin rights.</p>
</li>
<li>
<p>Keep only the Python versions you actually need (multiple side-by-side installs can trigger 1638-style conflicts within the same major/minor line).</p>
</li>
<li>
<p>Reboot before installing large workloads to clear pending operations.</p>
</li>
<li>
<p>Avoid running multiple installers at once.</p>
</li>
</ul>
<hr>
<p>If you’re stuck after trying the above, the fastest path is usually:</p>
<ol>
<li>
<p>Reboot → 2) Install your preferred Python manually → 3) In VS Installer, <strong>uncheck</strong> the CPython component → 4) Point VS to your Python.</p>
</li>
</ol></body></html>