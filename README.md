# Lynn Jepkemboi Bitok Portfolio Website

## Overview

This is a personal portfolio website for Lynn Jepkemboi Bitok, a software engineer specializing in web development, mobile applications, and IT consultancy. The website showcases my skills, experience, projects, services, and contact information in a clean, modern, and responsive single-page layout.<br> 
View my project at https://lynn-portfolio-theta.vercel.app/

## Project Structure

- `index.html`: The main HTML file containing all sections of the portfolio in a single-page scroll-down format. Sections include Home, About, Services, Projects, and Contact.
- `Style.css`: The CSS stylesheet defining the visual styles, layout, and responsive design for the website. It includes support for light and dark themes with CSS variables and media queries.
- `Images/`: Directory containing all image assets used in the website, including background images, project images, and profile pictures.

## Functionality

### Navigation

- The website uses a fixed navigation bar with links to each section on the page.
- Clicking a navigation link smoothly scrolls to the corresponding section.
- On mobile devices, the navigation menu collapses into a hamburger menu for better usability.

### About Section Tabs

- The About section contains tabs for Skills, Experience, and Education.
- Clicking a tab displays the relevant content without reloading the page.

### Contact Form

- The contact form allows users to send messages directly from the website.
- Form submissions are sent to a Google Sheets backend via a Google Apps Script.
- Users receive feedback on successful or failed submissions.

## Responsive Design

- The website is fully responsive and adapts to different screen sizes, including desktops, tablets, and mobile devices.
- Media queries adjust layout, font sizes, and navigation behavior for optimal user experience on all devices.

## How to Use

1. Open `index.html` in any modern web browser.
2. Use the navigation bar to explore different sections.
3. Use the tabs in the About section to view Skills, Experience, and Education.

## Technologies Used

- HTML5
- CSS3 (including CSS variables and media queries)
- Font Awesome for icons

## Notes

- Ensure internet connectivity to load Font Awesome icons.

## Future Recommendations

## Dark/Light Mode

- Users will be able to toggle between dark and light themes using the moon/sun icon in the navigation bar.
- The selected theme is saved in localStorage and applied on subsequent visits.
- Background images and color schemes will adjust according to the selected theme.
 Add `script.js`: The JavaScript file will handle interactive features such as:
  - Tab navigation within the About section (Skills, Experience, Education).
  - Responsive navigation menu toggle for mobile devices.
  - Dark/Light mode toggle with theme persistence using localStorage.
  - Contact form submission to Google Sheets via a Google Apps Script.

## License

This project is for personal portfolio use.

---

For any questions or collaboration inquiries, please use the contact form on the website or reach out via the provided social media links.

