```
# Gemfile
gem 'simple_form'
```

```
$ bin/rails generate simple_form:install --bootstrap
```

* Replace `config/initializers/simple_form_bootstrap.rb` (which applies to Bootstrap 4) with [`config/initializers/simple_form_pattern_fly.rb`](https://github.com/bazzel/patternfly-rails/blob/master/config/initializers/simple_form_pattern_fly.rb)
* Patch SimpleForm::ErrorNotification, see [`config/initializers/extensions/simple_form/error_notification.rb`](https://github.com/bazzel/patternfly-rails/blob/master/config/initializers/extensions/simple_form/error_notification.rb)
* Extend SimpleForm::FormBuilder, see [`config/initializers/extensions/simple_form/form_builder.rb`](https://github.com/bazzel/patternfly-rails/blob/master/config/initializers/extensions/simple_form/form_builder.rb)
* Add view helper for displaying Flash messages in [PatternFly style](https://www.patternfly.org/pattern-library/communication/inline-notifications/), see [`app/helpers/pattern_fly_helper.rb`](https://github.com/bazzel/patternfly-rails/blob/master/app/helpers/pattern_fly_helper.rb) (which requires [`lib/pattern_fly/alert.rb`](https://github.com/bazzel/patternfly-rails/blob/master/lib/pattern_fly/alert.rb) and [`lib/pattern_fly/icons.rb`](https://github.com/bazzel/patternfly-rails/blob/master/lib/pattern_fly/icons.rb)).
* Use [Bootstrap DatePicker](https://bootstrap-datepicker.readthedocs.io/en/latest/) for date fields by redefining the SimpleForm DateTimeInput, see [`app/inputs/date_time_input.rb`](https://github.com/bazzel/patternfly-rails/blob/master/app/inputs/date_time_input.rb)
* Update CSS, see [`app/javascript/styles/modules/_form.scss`](https://github.com/bazzel/patternfly-rails/blob/master/app/javascript/styles/modules/_form.scss).