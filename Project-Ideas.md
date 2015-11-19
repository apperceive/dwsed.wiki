#### Welcome to the dwsed wiki!

Just some ideas here for an app or tool to make it easy to see effects of styles on webform submission emails.

Something better than: fill out form, submit, get email, make changes, rinse, repeat

##### General thoughts:
- goal: live preview webform submission email output
- interactive? use with gulp? npm?
- takes \[\] tokens in text file to html output (or text for multi-mime)
- has support for standard output types (date, textfield, textarea, markup, fieldset, hidden etc)
- output sequential rows? lists of name values? tables?
- handlers for various component 'kinds': values, markup, layout/fieldset/table
- respect settings: markup show on mail, form, both (but not preview?)
- do the same for preview, but using html instead
- assumes exiting webform node and submission 
- simple data entry form for sample data to simulate form (also, just use form). for rabid data enry. 
- support loops and conditionals in output
- would be cool if this could help with email tips/limits/styles, etc
- is this a module? drush plugin? web page? service?


##### Simple example - proof of concept

```php
// sln example
$nid = 117;   // must be a webform (not a project!!!)
$node = node_load($nid);
$sid = 191;
$submission = webform_get_submission($nid, $sid);
$m = "template goes here with date of [submission:date:long] and project id is [submission:values:sln_project_id]";
// convert styles to classes
$m = webform_replace_tokens($m, $node, $submission, 'test@example.com', true);
dpm(array($node,$submission));
drupal_set_message($m);
```

#### Potentially useful snippets ...

##### How to show tokens in Drupal:

```php
$form['tokens'] = array(
  '#theme' => 'token_tree',
  '#token_types' => array('node'), //  what are other types we want? submission, webform?
  '#global_types' => FALSE,
  '#click_insert' => FALSE,
);

print drupal_render($form);
```

##### How webform module prepares email body:

```php
  // Pass through the theme layer if using the default template.
  if ($email['template'] == 'default') {
    $email['message'] = theme(
      array(
        'webform_mail_' . $node->nid, 
        'webform_mail', 
        'webform_mail_message'
      ), 
      array(
        'node' => $node,
        'submission' => $submission,
        'email' => $email
      )
    );
  }
  else {
    $email['message'] = $email['template'];
  }
  $email['message'] = webform_replace_tokens($email['message'], $node, $submission, $email, (boolean)$email['html']);


```

