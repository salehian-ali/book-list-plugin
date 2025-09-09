# Book List Plugin

A simple WordPress plugin to manage and display a list of books on any page or post using a shortcode.

## Description

This plugin provides the following features:
-   Creates a custom database table `wp_books` to store book information.
-   Provides a simple form to add new books (title, author, published year).
-   Displays the list of all books from the database.
-   All input data is validated and sanitized for security.
-   Uses the `$wpdb` global object for all database interactions.

## Installation

1.  Download the plugin files as a `.zip` archive.
2.  Navigate to your WordPress admin dashboard, go to **Plugins > Add New**.
3.  Click on the **Upload Plugin** button at the top of the page.
4.  Upload the `.zip` file you downloaded.
5.  Activate the plugin through the 'Plugins' menu in WordPress.

Upon activation, the plugin will automatically create the `wp_books` database table.

## How to Use

To display the book list and the form for adding new books, simply add the following shortcode to any page or post:


`[book_list]`


This will render the complete list of books and a form to submit new entries on the front-end of your website.
