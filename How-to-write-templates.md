1. Every template in /application/views/templates/ folder must have this file structure:
![alt text](https://raw.githubusercontent.com/kirilkirkov/Shopping-Cart-Solution-CodeIgniter/master/github/templateFileStructure.png "Logo Title Text 1")

2. Every file name is for the page that will show.
3. Page urls are
  * / - for home page (home.php)
  * /checkout - checkout page (checkout.php)
  * /shopping-cart - shopping cart page (shopping_cart.php)
  * /contacts - contacts page (contacts.php)
  * /page/pageName - every textual page added from administration (dynPage.php)
  * /blog - blog (blog.php)
  * /blog/myarticle_1 - blog articles preview (view_blog_post.php)
  * /myProduct_1 - online store product preview (view_product.php)
4. *_parts/footer.php* and *_parts/header.php* are loaded in every of this pages
5. Url for load cssfile.css from your css folder is *base_url('templatecss/nameOfFile.css')*
6. Url for load jsfile.js from your js folder is *base_url('templatejs/nameOfFile.js')*
7. Comming variables from controllers to views you can see in each conroller (names of controllers are equal to views)