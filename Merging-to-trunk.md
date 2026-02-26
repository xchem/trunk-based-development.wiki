In trunk-based development developers can use trunk (and commit directly to it) but our advice is to always use a branch and introduce (and maintain) a robust set of tests that are run via a CI process. if you do this there is one simple rule ... **No commit pushed to the repository trunk should jeopardise the ability to "go live"**. And to minimise the risk that you cannot go live: -

1.  Never merge code into trunk that breaks the CI process

