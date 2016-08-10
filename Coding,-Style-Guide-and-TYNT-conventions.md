## WP Core conventions

Most of these conventions are borrowed from the [WordPress style guide](https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/). Just follow the PHP style guide; the HTML, CSS and JS guides don't really matter too much given standardised HTML5 conventions. Key points include:

Use underscores not camelCase for function names and variable names e.g. 

    the_title()
    $tynt_retrieved_posts

Always add a space inside function parentheses e.g. 

    add_meta_box( 'tynt-article-meta', 'TYNT article options' )

## Our TYNT conventions
### Prefix TYNT specific functions

As much as possible, prefix our function names with `tynt_`. This will (a) make it clear that it's a function that has been created for the TYNT theme, and (b) avoid naming conflicts in the global namespace, because most WordPress functions operate in the global namespace.

### Put action hooks above function definitions

This is correct

    add_action( 'admin_menu', 'tynt_add_something' );
    function tynt_add_something(){
      // blah blah
    }

This is _incorrect_

    function tynt_add_something(){
      // blah blah
    }
    add_action( 'admin_menu', 'tynt_add_something' );

## Omit the end PHP tag

[Omitting the closing PHP tag at the end of a file is preferred](https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/#remove-trailing-spaces)
