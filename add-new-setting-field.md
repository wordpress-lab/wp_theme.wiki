to add new setting field in wp admin we need
                 
                      1. add_settings_field()
                      2. register_setting() // 2nd parameter common for all field and will be use in get_option to return array/ get all field of form . 
                      3. add_action( 'admin_init', 'a_call_back_function' );
                      4. get_option()
                      5. add_settings_section() 
        
example:

   
          <?php
     function wporg_settings_init()
    {
    // register a new setting for "reading" page
    register_setting('reading', 'wporg_setting_name');
 
    // register a new section in the "reading" page
    add_settings_section(
        'wporg_settings_section',
        'WPOrg Settings Section',
        'wporg_settings_section_cb',
        'reading'
    );
 
    // register a new field in the "wporg_settings_section" section, inside the "reading" page
    add_settings_field(
        'wporg_settings_field',
        'WPOrg Setting',
        'wporg_settings_field_cb',
        'reading',
        'wporg_settings_section'
     );
   }
 
    /**
    * register wporg_settings_init to the admin_init action hook
    */
    add_action('admin_init', 'wporg_settings_init');
 
    /**
    * callback functions
    */
 
    // section content cb
    function wporg_settings_section_cb()
     {
    echo '<p>WPOrg Section Introduction.</p>';
     }
 
       // field content cb
      function wporg_settings_field_cb()
      {
    // get the value of the setting we've registered with register_setting()
    $setting = get_option('wporg_setting_name');
    // output the field
    ?>
    <input type="text" name="wporg_setting_name" value="<?= isset($setting) ? esc_attr($setting) : ''; ?>">
    <?php
      }