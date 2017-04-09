for setting we will use add_options_page() . see [options](https://codex.wordpress.org/Function_Reference/add_options_page)
for Appearance we will use add_theme_page() . see [theme](https://codex.wordpress.org/Function_Reference/add_theme_page)

     add_action('admin_menu', 'my_plugin_menu');

      function my_plugin_menu() {
	add_theme_page('My Plugin Theme', 'My Plugin', 'edit_theme_options', 'my-unique-identifier', 'my_plugin_function');
         }


Notes: Must create call back function for render something in page and function will define as argument in add_options_page() or add_theme_page().