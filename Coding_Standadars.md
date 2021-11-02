Naming Conventions

Use lowercase letters in a variable, action/filter, and function names (never camelCase). Separate words via underscores. Don’t abbreviate variable names unnecessarily; let the code be unambiguous and self-documenting.

` function some_name( $some_variable ) { [...] }`

Class names should use capitalized words separated by underscores. Any acronyms should be all upper case.

`class Walker_Category extends Walker { [...] }`
`class WP_HTTP { [...] }`

Constants should be in all upper-case with underscores separating words:

` define( 'DOING_AJAX', true );`

Declaring Arrays

Using long array syntax ( array( 1, 2, 3 ) ) for declaring arrays is generally more readable than short array syntax ( [ 1, 2, 3 ] ), particularly for those with vision difficulties. Arrays must be declared using long array syntax.
Closures (Anonymous Functions)

Where appropriate, closures may be used as an alternative to creating new functions to pass as callbacks. Closures must not be passed as filter or action callbacks, as they cannot be removed by remove_action() / remove_filter(). For example:

`$caption = preg_replace_callback(`
    `'/<[a-zA-Z0-9]+(?: [^<>]+>)*/',`
    `function ( $matches ) {`
        `return preg_replace( '/[\r\n\t]+/', ' ', $matches[0] );`
    `},`
    `$caption`
`);`

Multiline Function Calls

When splitting a function call over multiple lines, each parameter must be on a separate line. Single line inline comments can take up their own line. Each parameter must take up no more than a single line. Multi-line parameter values must be assigned to a variable and then that variable should be passed to the function call.

`$bar = array(`
    `'use_this' => true,`
    `'meta_key' => 'field_name',`
`);`
`$baz = sprintf(`
    `/* translators: %s: Friend's name */`
    `esc_html__( 'Hello, %s!', 'yourtextdomain' ),`
    `$friend_name`
`);`
 
`$a = foo(`
    `$bar,`
    `$baz,`
    `/* translators: %s: cat */`
    `sprintf( __( 'The best pet is a %s.' ), 'cat' )`
`);`

Method and Function Calls

When making a method or function call, there MUST NOT be a space between the method or function name and the opening parenthesis, there MUST NOT be a space after the opening parenthesis, and there MUST NOT be a space before the closing parenthesis. In the argument list, there MUST NOT be a space before each comma, and there MUST be one space after each comma.

`<?php`
`bar();`
`$foo->bar($arg1);`
`Foo::bar($arg2, $arg3);`

Abstract, final, and static

When present, the abstract and final declarations MUST precede the visibility declaration. When present, the static declaration MUST come after the visibility declaration.

`<?php`
`namespace Vendor\Package;`

`abstract class ClassName`
`{`
    `protected static $foo;`

    `abstract protected function zim();`

    `final public static function bar()`
    `{`
        `// method body`
    `}`
`}`

Methods

Visibility MUST be declared on all methods. Method names SHOULD NOT be prefixed with a single underscore to indicate protected or private visibility. Method names MUST NOT be declared with a space after the method name. The opening brace MUST go on its own line, and the closing brace MUST go on the next line following the body. There MUST NOT be a space after the opening parenthesis, and there MUST NOT be a space before the closing parenthesis. A method declaration looks like the following. Note the placement of parentheses, commas, spaces, and braces:

`<?php`
`namespace Vendor\Package;`

`class ClassName`
`{`
    `public function fooBarBaz($arg1, &$arg2, $arg3 = [])`
    `{`
        `// method body`
    `}`
`}`

Method Arguments

In the argument list, there MUST NOT be a space before each comma, and there MUST be one space after each comma. Method arguments with default values MUST go at the end of the argument list.

`<?php`
`namespace Vendor\Package;`

`class ClassName`
`{`
    `public function foo($arg1, &$arg2, $arg3 = [])`
    `{`
        `// method body`
    `}`
`}`

Namespace and Use Declarations

When present, there MUST be one blank line after the namespace declaration.
When present, all use declarations MUST go after the namespace declaration.
There MUST be one use keyword per declaration.
There MUST be one blank line after the use block.
For example:

`<?php`
`namespace Vendor\Package;`

`use FooClass;`
`use BarClass as Bar;`
`use OtherVendor\OtherPackage\BazClass;`

// ... additional PHP code ...

Single and Double Quotes

Use single and double quotes when appropriate. If you’re not evaluating anything in the string, use single quotes. You should almost never have to escape quotes in a string, because you can just alternate your quoting style.
Example:

`echo '<a href="/static/link" title="Yeah yeah!">Link name</a>';`

Indentation

Code MUST use an indent of 4 spaces, and MUST NOT use tabs for indenting. Exception: if a block of code that would be more readable if things are aligned, use spaces.