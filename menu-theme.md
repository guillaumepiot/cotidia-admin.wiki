On your project level you will need to override the admin base template (`admin/base.html`) and include some styles as extra header. Please follow the example below:

```html
{% extends "admin/base.html" %}
{% load staticfiles %}

{% block header_scripts %}
{{block.super}}
<style>
    @font-face { font-family: NBInternationalPro; font-weight: 300;   src: url('{% static 'fonts/NBInternationalPro-Lig.otf' %}');}
    @font-face { font-family: NBInternationalPro;                     src: url('{% static 'fonts/NBInternationalPro-Reg.otf' %}');}
    @font-face { font-family: NBInternationalPro; font-weight: bold;  src: url('{% static 'fonts/NBInternationalPro-Bol.otf' %}');}
    @font-face { font-family: NBInternationalPro-Mono;                src: url('{% static 'fonts/NBInternationalPro-Mono.otf' %}');}

    body{
        --menu_background_color: #232626;
        --menu_background_color_mobile: #232626;
        --menu_link_background_color_hover: #75C2C6;
        --menu_link_background_color_hover_mobile: #75C2C6;
        --menu_link_background_color_active: #88dee2;
        --menu_link_background_color_active_mobile: #88dee2;
        --menu_background_color_section: #75C2C6;

        font-family: "NBInternationalPro", sans-serif;
    }

    .btn {
        font-family: "NBInternationalPro", sans-serif;
    }

</style>
{% endblock header_scripts %}
```