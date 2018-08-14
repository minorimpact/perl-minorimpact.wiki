# Introduction

## MinorImpact.pm

### Passing Parameters

    { 
      parameter1 => 'one',
      parameter2 => 'two'
    }

### Examples

index.cgi:

    use MinorImpact;

    MinorImpact::www({ actions => { index => \&hello, hello=> \&hello } });

    sub hello {
        print "Content-type: text/html\n\n";
        print "Hello world\n";
    }

http://<server>/cgi-bin/index.cgi?a=hello
http://<server>/cgi-bin/hello

Output:

    Hello World


