## Hosting
**DigitalOcean** <br>
<p>Digital Ocean is a cloud infrastructure provider that offers cloud services that help deploy and scale applications that run simultaneously on multiple computers. OpenLiteSpeed WordPress,version: 5.3.2 for Ubuntu 18.02, was used to host our project. This is an Open Source edition of LiteSpeed Web Server Enterprise which contains all of its essential features. It provides enormous scalability, and an accelerated hosting platform for WordPress. Not only does it provide an  IPv6 and a Private and Floating IP address, it also creates a virtual server, gives resources to run the site on and contains the site's database. The successful operation of the website is dependent on OSL. <p>
The login function is handled by WordPress and all form data is sent to the admin e-mail address.

***
## Plugins Used
* <b> WooCommerce</b>  
      <p> This is a flexible, open-source e-commerce solution built on WordPress. Some key features include: the Product, Cart, and Checkout pages, enabling secure payments by credit card and alternatives, configurable shipping options, allowance to integrate content and commerce across your site via modular blocks, Facebook integration, sale analytics and Central store dashboard with key metrics.  </p>
      <p>WooCommerce allows store managers to independently run their e-commerce site without the need for a web developer. The store's site design starts with a theme of the developer's(person creating the website) choice, from there it permits the easy creation, modification, and scaling of the store. WooCommerce oversees functionalities relevant to an e-commerce site since it was developed specifically for this purpose. In addition to the previously stated feature, it also covers subscriptions, memberships, bookings if necessary, product bundles, site customization, shipping options like tracking, marketplace integration and advertisements and so much more. </p>

* <b>Woocommerce Stripe Gateway</b> 
     <p> This plugin extends WooCommerce, allowing payments to be taken directly on the store via Stripe’s API.  It includes Apple Pay support, which means customers can pay using payment details associated with their Apple ID. In addition to Web Payments API support, in which customers can pay using payment details associated to their mobile devices, in browsers supporting the Web Payments API (Chrome for Android, among others). It ensures a simple way of accepting payments online. User billing information is stored within Stripe and is communicated with WooCommerce through the use of Token IDs </p>

* <b>Litespeed Cache</b>
     <p> This  is an all-in-one site acceleration plugin, featuring an exclusive server-level cache and a collection of optimization features. It is a highly customizable, high-performance page cache for dynamic content built into LiteSpeed Web Server. Enabling this cache in the hosting account speeds up Wordpress.</p>

* <b> Advanced Custom Fields</b> 
      <p> This plugin grants full control of the WordPress edit screens & custom field data. Its field builder allows the quick and easy addition of fields to WordPress edit screens. Fields include posts, users, taxonomy terms, media, comments as well as custom options pages. This was used to create the custom fields and relationships. </p>

* <b> Members</b>
      <p>This user, role, and capability editor plugin grants control over permissions a Wordpress site, a feature which is traditionally only available to developers who know how to manually code. Features include the editing, creation, and deletion of roles as well as capabilities for these roles, assigning of multiple roles to any user, granting of content permissions among others. This was used to create the user roles and specify permissions. </p>

***
# User roles and permissions
|Role | Capabilities Granted|
|---|---| 
Administrator | All |
Author | Posts: read, publish, edit,edit/delete published posts. |
Contributor | WordPress General: Read. <br> **Posts**: Read, edit and delete posts. |
Customer |Reviews: Publish, edit/delete published reviews. <br> Posts: Read. |
Editor | WordPress General: Manage links, moderate comments, read and unfilter HTML. <br> Posts: All. <br> Media: Upload files. <br> Pages: All. <br> Taxonomies: Manage categories|
Moderator | WordPress General: All. <br> Reviews: All. <br> Promotions: All except edit private promotions <br> Posts: All <br> Fields: All <br> Field Groups: All <br> Pages: All <br> |
Promoter | WordPress General: All <br> Promotions: All <br> Posts: Read <br> Fields: All <br> Field Groups: All <br> Pages: All <br> |
Shop Manager | WordPress General: Edit files, import, export, manage links, moderate comments, read <br> Orders: All <br> Coupons: All <br> Posts: All <br> Refunds: All <br> Variations: All <br> Products: All <br> Media: All <br> Pages: All <br> Taxonomies: All <br> Appearance: Edit theme option <br> Users: List <br> Custom: All except restrict content |
Subscriber | WordPress General: Read <br> Posts: Read <br> Pages: Read <br>|