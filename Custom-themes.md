Creating a theme is pretty straightforward!

## Add the theme to the theme options
In `app/models/league.rb`, add a symbolised slug (i.e. preceded by a colon) to the `theme` enum array
```
enum theme: [:default, :my_new_theme]
```
Now you can select that theme through the league options of your local instance.

## Apply some styles
There won't be any visible difference, but the app will add your theme slug to the `body`'s classes.
Create a SASS file in `app/assets/stylesheets/themes` which by convention you should give the same name as your theme (e.g. `my_new_theme.sass`)
Then add your styles, making sure to only apply them to `body.[your_theme]`:
```
body.my_new_theme
  color: red
```
Your styles should be applied!

## Contribute
If you'd like others to have access to the theme, consider creating a pull-request to have it merged into the master repo!

## What's SASS?
It's great! It's a cleaner syntax for CSS. Learn more at http://sass-lang.com/guide