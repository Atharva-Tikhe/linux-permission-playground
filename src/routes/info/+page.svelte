<main class="container montserrat-text info-panel">
    <h3>Understanding Linux File Permissions & Octal Codes</h3>
    <p>
        Linux uses a permission system to control who can access or modify files and directories. These permissions are divided into three categories: User (owner), Group, and Others (everyone else).
        Each category can have three types of permissions:
    </p>

    <pre class="jetbrains-mono-text-smaller">
    Read (r): Allows viewing the contents of a file or listing a directory.
    Write (w): Allows modifying a file or adding/removing files in a directory.
    Execute (x): Allows running a file as a program or entering a directory.
    </pre>
    <p>
    These permissions are represented both symbolically (like rwxr-xr--) and numerically using octal (base-8) codes. Each permission is assigned a numeric value:    </p>
    <pre class="jetbrains-mono-text-smaller">
    Read = 4
    Write = 2
    Execute = 1
    </pre>

    <p>
    Add the values for each category to get a single digit — for example:
    </p>
    <pre class="jetbrains-mono-text-smaller">
    7 (4+2+1) means read, write, and execute permissions (full access).
    5 (4+0+1) means read and execute but no write.
    </pre>
    <p>
    When combined for User, Group, and Others, you get a three-digit octal code like 754. This code can be used with commands like chmod to set file permissions efficiently.
    Learning this system helps you keep your Linux environment secure and well-organized!
    </p>
</main>