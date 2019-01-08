Welcome to the svyThemeRoller wiki!

## Bootstrap 12Grid and Margins

When nesting responsive form using tab/tabless panels, the inner form usually have an extra 15px margin left & right. To remove the margin set the styleClass margin-reset

| class selector              | summary                   |
| :---------------------------- | :------------------------ |
| margin-reset | to be used on tabs/tabless when containing a nested responsive form having row has top layout container |

## General

| class selector              | summary                   |
| :---------------------------- | :------------------------ |
| full-size | |
| full-width | |
| full-height | |
| width-auto | |
| no-border | |
| border | |
| border-default | |
| border-top,border-bottom,border-right,border-left | |
| margin-10 | |
| margin-top-10,bottom,left,right | |
| margin-20 | |
| margin-top-20,bottom,left,right | |
| margin-30 | |
| margin-top-30,bottom,left,right | |
| padding-10 | |
| padding-top-10,bottom,left,right | |
| padding-20 | |
| padding-top-20,bottom,left,right | |
| padding-30 | |
| padding-top-30,bottom,left,right | |
| clickable | |
| clickable-hover | |
| inactive | sets an opacity of 0.6 to indicate an inactive element of container |


## Colors & Branded classes

Most of the classes supports branded colors (see [branded classes](#branded-classes)).
Branded colors defines the color schema for the branded classes selector; use branded selectors to highlight specific elements of your solutions, for instance you can use the selector .btn-danger on the delete button to color it as red.
For each branded color variable there is a @_brand_-color-inverse which is used to create a color contrast between the background and foreground.

| Brands              | summary |
| :---------------------------- |:------|
| primary | use @brand-primary color |
| tertiary | use @brand-tertiary color |
| success | use @brand-success color |
| info | use @brand-info color |
| danger | use @brand-danger color |
| warning | use @brand-warning color |

### Branded Classes
Branding colors can be used in different class selectors, the following class selectors supports the branded colors.

| class selector              | summary                   |
| :---------------------------- | :------------------------ |
| bg-primary | sets the background color (and default color) |
| btn-primary | sets the style of a button (background & color) |
| btn-primary-outline | sets the style of a button (color & background) |
| text-primary | sets the color of a text |
| form-primary | sets the background color of an input field |

## Background colors
| class selector              | summary                   |
| :---------------------------- | :------------------------ |
| bg | sets the background color (and default foreground color) to the @body-bg value |
| bg-inverse | sets the background color (and default inverse foreground color) to the @body-bg-inverse value |
| bg-main | sets the background color (and foreground color) to the @main-color value |
| bg-_brand_ | use any of the brand colors to set background and foreground color |

## Typography

Selector applicables on labels and icons

| class selector              | summary                   |
| :---------------------------- | :------------------------ |
| clickable | shows a pointer cursor |
| clickable-hover | shows a pointer cursor with a darker background color during hover and focus |
| text-center| center the text of a label; note the label will use the entire horizontal space in responsive forms |
| text-uppercase | |
| text-lowercase | |
| text-underline | |
| font-weight-bold | |
| h1,h2,h3,h4,h5,h6 | sets the font size |
| text-_brand_ | use the branded color as foreground |

## Buttons

Selector applicables on buttons

| class selector              | summary                   |
| :---------------------------- | :------------------------ |
| btn-round | button with extremely rounded borders |
| btn-xs,sm,md,lg | an extra small, small, medium (default) and large button |
| btn-_brand_ | use the branded color for the button background |
| btn-outline-_brand_ | use the branded color for the button foregrounds and the inverse branded color for the background |
| text-uppercase | |
| text-lowercase | |
| text-underline | |
| font-weight-bold | |
| h1,h2,h3,h4,h5,h6 | sets the font size |

## Input Fields

| Input Fields class selector   | summary    |
| :---------------------------- | :------------------------ |
| text-_brand_ | use the branded color as foreground for input fields |
| form-_brand_ | use the branded color as background for input fields |
| form-invalid | used to mark an input field as invalid |

## Checkgroups

| Checkgroups class selector   | summary    |
| :---------------------------- | :------------------------ |
| check-horizontal | use the branded color as foreground for input fields |
| check-spacing-10,20,30 | sets spacing across radio or check for a checkgroup |

## Navbar

| Navbar class selector         | summary                   |
| :---------------------------- | :------------------------ |
| navbar-default |  |


## NG Grids

| NG Grids class selector         | summary                   |
| :---------------------------- | :------------------------ |
| ag-theme-servoy |  |

# 12 Grid Layout Containers

| Inline Group Container     | summary               |
| :---------------------------- | :------------------------ |
| input-group-xs | sets a min height of 22px to the left and right inline group containers. applicable only to the inline-group 12 Grid layout  |
| input-group-sm | sets a min height of 30px to the left and right inline group containers. applicable only to the inline-group 12 Grid layout  |
| input-group-md | sets a min height of 34px to the left and right inline group containers. applicable only to the inline-group 12 Grid layout  |
| input-group-lg | sets a min height of 44px to the left and right inline group containers. applicable only to the inline-group 12 Grid layout  |