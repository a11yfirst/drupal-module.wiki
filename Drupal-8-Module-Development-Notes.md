## Summary of A11yFirst Drupal 8 Integration Issues

| Plug-in/Feature  | Status  | Issues  | 
|---|---|---|
| Header/Paragraph  | Complete  | A11yFirst skin issues  | 
| Inline Styles Combo  |  Complete  | A11yFirst skin issues  |  
| A11yFirst Help  |  Complete  | A11yFirst skin issues  | 
| A11yLink  | development  | Need to understand Drupal integration issues  |   
| A11yHelp  | development  | Need to understand Drupal integration issues  |   
| A11First Skin CSS | development  | Need to write code to test [Drupal 8 CKEditor API ](https://www.drupal.org/docs/8/api/ckeditor-api/overview) | 

## Drupal 8 Development Resources

* [CKEditor API Overview](https://www.drupal.org/docs/8/api/ckeditor-api/overview)
* [Text Editor API](https://www.drupal.org/docs/8/api/text-editor-api)
* [Introduction to Form API](https://www.drupal.org/docs/8/api/form-api/introduction-to-form-api)
* [Using ES6 in Drupal development](https://www.drupal.org/node/2815083)

## Drupal Image Plugin Issues

### Allow `title` attribute in `img` element

1. need to edit the properties in the following files for `title` attribute **not** to be filtered out:
    * `allowed_html` property in `core/profiles/demo_umami/config/install/filter.format.basic_html.yml`
    * `allowed_html` property in`core/profiles/standard/config/install/filter.format.basic_html.yml`
    * `basic_html` property in`core/modules/system/tests/src/Functional/Update/FilterHtmlUpdateTest.php`
1. Need to add `title` information to widget.data for image element in `core/assets/vendor/ckeditor/ckeditor.js` file based on the changes we did for a11yfirst image plugin.