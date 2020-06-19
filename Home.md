Welcome to the svyThemeRoller wiki!

Since Servoy 8.4 when creating a Servoy NG Client solution or module, it is possible to enable the usage of a Servoy default less theme, 
that styles the basic components and configures the colors, borders or fonts used in the application.

If 'Add default .less theme' is checked in the New solution wizard, the properties.less and <solution_name>.less files are generated in the media node of the solution:

The properties.less file contains the theme properties, which are defined as less variables. The Servoy theme can be configured by changing the values of the properties defined in the properties.less file. NOTE CAREFULLY: you should change only the value of the defined variables. You should not remove any less variable or add any new less variable. 

The solution .less file may contain your own css/less styles and using variables from the properties.less file is allowed. Here you can also add your own .less variables which can be used in your own less style.


For example you can change the value of the @main-color variable to use a different primary color applied to your theme. You can use any applicable CSS or LESS value as:  #E9720B, orange, lighten(#E9720B, 10%)...  You can also reference other less variables applicable to the same property, like @text-color-inverse: @text-color.

<pre>
@main-color: #E9720B;                           /* Main color */
@main-color-inverse: #FFF;                      /* Main color inverse */
@main-color-light: lighten(@main-color, 10%);   /* Main color light lighten(@main-color, 28%); #F9DB89 */
@main-color-dark: darken(@main-color, 15%);     /* Main color dark EB8C39 */
 
@secondary-color: #18222C;                      /* Secondary color */
@secondary-color-inverse: #FFF;                 /* Secondary color inverse */
@secondary-color-light: #464E56;                /* Secondary color light*/
@secondary-color-dark: #364453;                 /* Secondary color dark*/
....
 
@text-color : #777777;                          /* Text color */
@text-color-inverse: @text-color;               /* Text color inverse */
....
</pre>

For further details see the Servoy wiki page [Styling with LESS (using default shipped servoy less file)](https://wiki.servoy.com/pages/viewpage.action?pageId=31752222)

# CSS Theme classes

The Servoy themes provides a set of utilities classes which can be applied to Servoy elements. See below the list of classes which can be used when the LESS theme is enabled.

## General

| class selector              | summary                   |
| :---------------------------- | :------------------------ |
| full-size | |
| full-width | |
| full-height | |
| width-auto | |
| no-border | |
| border-default | |
| border-_brand_ | See [Colors & Branded classes](#colors--branded-classes) |
| border-top,border-bottom,border-right,border-left | |
| margin-10 | |
| margin-top-10,bottom,left,right | |
| margin-15 | |
| margin-top-15,bottom,left,right | |
| margin-20 | |
| margin-top-20,bottom,left,right | |
| margin-30 | |
| margin-top-30,bottom,left,right | |
| padding-10 | |
| padding-top-10,bottom,left,right | |
| padding-15 | |
| padding-top-15,bottom,left,right | |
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
| border-primary | sets the border color |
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

## Tables

| Tables class selector         | summary                   |
| :---------------------------- | :------------------------ |
| no-row-selected | remove the highlighted color for the selected row of a table. Since 2019.06 |
| align-left | can be applied to the column styleClass or header styleClass; align the content of the column or of the header to the left. Since 2020.06 |
| align-center | can be applied to the column styleClass or header styleClass; align the content of the column or of the header to the center. Since 2020.06 |
| align-right | can be applied to the column styleClass or header styleClass; align the content of the column or of the header to the right. Since 2020.06 |

## NG Grids

| NG Grids class selector         | summary                   |
| :---------------------------- | :------------------------ |
| ag-theme-servoy | A new theme to be used for the NG Grid components. Using this theme is possible to make use of the ng-table* style selectors which are not applied for other themes of the NG Grid components. Since 2019.06 |

# 12 Grid Layout Containers

| Inline Group Container     | summary               |
| :---------------------------- | :------------------------ |
| input-group-xs | sets a min height of 22px to the left and right inline group containers. applicable only to the inline-group 12 Grid layout  |
| input-group-sm | sets a min height of 30px to the left and right inline group containers. applicable only to the inline-group 12 Grid layout  |
| input-group-md | sets a min height of 34px to the left and right inline group containers. applicable only to the inline-group 12 Grid layout  |
| input-group-lg | sets a min height of 44px to the left and right inline group containers. applicable only to the inline-group 12 Grid layout  |


## Bootstrap 12Grid and Margins

When nesting responsive form using tab/tabless panels, the inner form usually have an extra 15px margin left & right. To remove the margin set the styleClass margin-reset

| class selector              | summary                   |
| :---------------------------- | :------------------------ |
| margin-reset | to be used on tabs/tabless when containing a nested responsive form having row has top layout container |
