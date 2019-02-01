<h4>Silent Install</h4>

<p>From the command line, enter in the installer exe with /S at the end. Note that the /S is case sensitive, and /s will not work.</p>
<pre>dragdropconfirm_installer.exe /S</pre>

<br />

<h4> Customize The Text</h4>
<p>
    You can create registry entries to customize the text displayed on the messagebox. The location of the registry key is: <code>HKEY_LOCAL_MACHINE\SOFTWARE\DragDropConfirm</code>

Note that if you are on a 32 bit machine, this key will already exist, and will have an <code>Install_Dir</code> value. If you are on 64 bit, you will have to create the key. The <code>Install_Dir</code> value will be in a key in the location: <code>HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\DragDropConfirm</code>
</p>

<p>The keys you can create are:</p>
<table border="1">
    <thead>
        <tr>
            <td><strong>Value Name</strong></td>
            <td><strong>Type</strong></td>
            <td><strong>Default Data</strong></td>
        </tr>
    </thead>
    <tbody>
        <tr style="font-family: monospace;">
            <td>AskTitle</td>
            <td>REG_SZ</td>
            <td>Hold up there...</td>
        </tr>
        <tr style="font-family: monospace;">
            <td>AskDescription</td>
            <td>REG_SZ</td>
            <td>Are you sure you want to move the file(s) or folder(s)?</td>
        </tr>
        <tr style="font-family: monospace;">
            <td>ItemText</td>
            <td>REG_SZ</td>
            <td>&amp;Move here</td>
        </tr>
        <tr style="font-family: monospace;">
            <td>ShowDefaultText</td>
            <td>REG_DWORD</td>
            <td>0</td>
        </tr>
    </tbody>
</table>
<p>
    The <code>AskTitle</code> and <code>AskDescription</code> keys are obviously for customizing the text in the prompt. More about the other two below...
</p>

<p>
    Note that if you are on a 64-bit machine and you want to add these values, you will need to add them in both locations mentioned above. This is because 64 bit Windows uses the 64-bit dll in most cases which reads the non-Wow6432Node location, but occasionally uses the 32-bit dll which will access the other.
</p>

<p>To summarize, here are the registry keys you will be creating/editing:</p>
<table border="1">
    <tbody>
        <tr>
            <td>HKEY_LOCAL_MACHINE\SOFTWARE\DragDropConfirm</td>
            <td>Default on 32-bit and 64-bit Windows</td>
        </tr>
        <tr>
            <td>HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\DragDropConfirm</td>
            <td>64-bit only when emulating 32-bit programs</td>
        </tr>
    </tbody>
</table>

<br />

<h4>Language Customization</h4>
<p>
    This is where the other two registry values come in handy: <code>ItemText</code> and <code>ShowDefaultText</code>. If you are not on an English edition of Windows, the confirmation prompt will most likely not work. This is because it looks for the ItemText value to compare to what is the current default menu item value. On English Windows, this is <code>&amp;Move here</code>.
</p>

<p>
    The first thing you will want to do is find out what the real value is on your Windows copy. You can easily do this by creating the <code>ShowDefaultText</code> value, and setting it to 1. When that key is set and equal to 1 (or any non-zero value really) it will display a dialog upon a drag and drop action, displaying whatever is the current default item value. If you are doing a move operation, it will be the value you want.
</p>

<p>
    Now once you know the value, create an <code>ItemText</code> value and set its data to that string you saw. If all goes well, the confirmation prompt should now be working.
</p>

<p>
    Note: for some reason I made it so that if the <code>ItemText</code> value exists, it will not check the <code>ShowDefaultText</code> value and therefore will not show the default value in a messagebox, even if the <code>ItemText</code> is the wrong value. Be sure the <code>ItemText</code> value does not exist if you are trying to retrieve the data you need to enter in that.
</p>