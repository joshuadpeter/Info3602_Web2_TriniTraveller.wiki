# Overview
The chosen domain is travel and the website is focused on exploring Trinidad and Tobago. Users will be able to read interesting facts and view popular attractions, making it easy to plan and organize their vacation when visiting Trinidad and Tobago. Each attraction provides details such as price, location, and any other details that are useful. Attractions such as tours also have the option to book online. 

Link to Website: [https://trinitraveller.000webhostapp.com/](https://trinitraveller.000webhostapp.com/) 

# Team: 
      Group 7
           - Joshua Peter – 816117607
           - Keturah Phillips – 816007849
           - Samantha Blanc – 816007464

# Goals
The goal of the project was to apply knowledge learned in the course Info3602-Web2 to a chosen website theme, in this case, travel.

The project focused on the following goals:
* Use of at least two custom post types with custom fields and relationships 
* User roles and permissions specified for at least two different types of users 
* Live, working search across the content on the site 
* Allows user generated content 
* Hosted online and deployed on a server 

These goals were achieved using the following methods:
* Custom post types in the form of blogpost and user comments
* The creation of two users, editor and contributor. 
* Use of the live search for tour listings.	
* Allowing for user comments to be made on blog posts.
* Wordpress website hosted using the free hosting resources available on 000webhost.com.

# Content Structure
## Sitemap
![SiteMap](https://raw.githubusercontent.com/PhillipsKeturah/INFO3602/master/Sitemap.png?token=ALWL33LC5PGYOYRHVSMPQ5S6U56BC)

After the user lands on the home page, menus and widgets can be used to take them to other pages. It is important for visitors to know, TriniTraveller is an online exploration website. The website is geared towards boosting the tourism sector in Trinidad and Tobago, by allowing local and foreign visitors the ability to sightsee and partake in our culture. Potential customers can book tours from our website at affordable prices.
## Content Types
1. Pages:
     * Gallery data includes subpages of additional descriptions on tours available. For example, the history and location of the Pitch Lake.
     * Contact content highlights the location of the company headquarters, our email details and telephone numbers if users require more information about featured attractions.
2. Blog Posts: This provides users with relevant and up-to-date facts and information about the trips provided by TriniTraveller.
3. Tours Posts: The data associated with this content is the list of tours, destination images and the price of the tours. Moreover, a contact form is attached to each post to allow customers to register and book any expedition of choice.
4. Service(s) Descriptions: User generated content of their first-hand experiences in partaking in our tours is highlighted in this section. As well as, visitors can leave comments asking questions about the aforementioned experiences.

## Taxonomies 
TriniTraveller has a taxonomy of tours and experiences. Our blogs remain uncategorized and without tags to allow for reviews to be fair and unbiased, by not being ranked based on a category of “Best” or “Worst” reviews. TriniTraveller hired an events planner and secretary who have the role of editor and contributor respectively. The editor would group new tours/excursion/trips together to forge post relationships between them. In addition, the contributor would be responsible for linking user experiences to the specific tour.

## Page templates
* The Home page provides a plethora of information while being concise. The header and footer bar display the company’s contact information and menu options. The gallery section is shown first to give users a sense of the tours co-ordinated by TriniTravellers. Next, the team working at TriniTravellers is presented for visitors to know the website has reputable creators and developers. Lastly, a snippet of blog post by previous users who booked tours on the website is shown. This is done so users can hear unbiased feedback from clients on the tours provided.
* Blogs, Tours and Contact pages have a predefined layout utilizing SiteOrigin and Gutentor page builders (plugins). Widgets are applied for formatting sidebars and columns. An excerpt of the related menu is shown on these pages which leads to more detailed pages, to follow the ‘3-click rule’. All information is further listed in chronological order.
## Wireframe Diagram of Home Page
[[WireFrame2.jpg|WireFrame]]

# Design
The design of this project was based the Wordpress theme: http://www.acmethemes.com/demo/?theme=travel-way&ref=38. This theme was chosen as it contained the necessary components for the base of a travel website. The layouts provided were clean and well presented with adequate spacing and grid systems for quick viewing, suitable for our target audience. 

Bright colours and striking pictures used in the design to grab users attention. The animations used in the design were added using widgets provided by the theme and original Wordpress widgets.


# Functionality
The following are the functionality available on the TriniTraveller website:
* Two user roles with the role of editor and contributor. A user with an editor role is capable of publishing and managing all posts while a user with a contributor role is capable of writing and managing their own posts but have no publishing capabilities. The two users were created on the WordPress dashboard, by filling out the add new user form available on the user section.
* Live search was implemented on the tours page to allow the user the ability to pull the tour they searched for to the top of the page easily in view of the users. This was done by adding JavaScript code to the tours page. The JavaScript used a listener to detect when the user would input a single character into the search bar and that character will be checked against the specified search content, in this case the tours available, to find any matches. All matches would then be displayed on the tours pages, this is down by getting the related post permalink and displaying all the content related to that specific tours post.
* Two post types, experiences, to display reactions of tourists and tours to showcase tours available for booking. These post types were added to the WordPress dashboard using php code in a file labelled ‘travellers_post_type’ in the mu-plugins folder. To integrate the newly created post types into the theme, a child theme with new template files for each post type had to be created. To create a child theme, a new folder called travel-way-child was created in the themes folder, in which two files, ‘functions.php’ and ‘styles.css’, were necessary for the child theme’s creation.
* To accept user added content, the comments post type available on the WordPress dashboard was enabled for blog posts.
* On each tour post there is a form available that can be used to book a tour, all the user must do is enter their name, email, subject and a message. After submitting the form a confirmation message will appear on the site and an email will be sent to the website administrator’s email who will complete the transaction. 
