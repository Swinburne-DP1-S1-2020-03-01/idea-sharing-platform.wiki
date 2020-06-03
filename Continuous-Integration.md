# CI documentation

## Tools used

We have been using Jenkins to run CI pipeline.

The whole pipeline will be divided into three build checks, each check is run by the local server of each member.

### HTML Validation Check

### JS + Jasmine Check

### PHP Syntax Check + PHPUnit test



`echo Running PHP syntax check`

`for file in `find -type f -name "*.php"`; do`
    `[ -f "$file" ] || continue`
    `output=`C:/php/php -l $file``
    `exitcode=$?`
    `echo $exitcode`
    `if [ $exitcode -ne 0 ];`
    `then `
        `echo "Stop build. Syntax error found at $file" `
        `echo "FAILURE"`
        `exit -1`
    `fi`
`done`

`exit 0`
