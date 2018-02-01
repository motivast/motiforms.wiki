## Filters reference

Hook into these filters to customize your Motiforms expirience.

| Filter                                                                                                       | Overview                                                                            |
|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| [mf_theme_directories](https://github.com/motivast/motiforms/wiki/Filters#user-content-mf_theme_directories) | Customize array used to provide theme directories where field templates are stored. |


### mf_theme_directories

Customize array used to provide theme directories where field templates are stored.

```php
/**
 * Customize theme directories
 * 
 * @param array $theme_directories Theme directories
 *
 * @return array
 */
function my_theme_directories( $theme_directories ) {
    
    // Customzie $theme_directories
    
    return $theme_directories;
}

add_filter( 'mf_theme_directories', 'my_theme_directories' );
```
