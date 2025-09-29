# ElevateFit: Personalized Progress Landing Page

## Project Description

This project is a static, fully **responsive landing page** built for a fictional fitness coaching startup, "ElevateFit." The design is focused on clear communication, strong typography, and modern layout techniques to ensure an excellent user experience across all devices.

## Technologies Used

* **HTML5:** Semantic page structure (e.g., `<header>`, `<section>`, `<footer>`).
* **CSS3:** Styling, color management using custom properties (`:root`), and responsiveness.

## Layout and Responsiveness

The page layout is built entirely using **modern CSS layout modules** to achieve full responsiveness without complex float or positioning hacks.

| Section | CSS Technique | Mobile Behavior (max-width: 600px) |
| :--- | :--- | :--- |
| **Header/Footer** | **Flexbox** | Navigation links and footer links **stack vertically**. |
| **Features** | **CSS Grid** | Features switch from a **3-column grid** (desktop) to a **1-column stack** (mobile) using a media query. |
| **Testimonials**| **Flexbox** | Testimonial cards **wrap** and take up full width to ensure quotes are highly readable. |

## Sections

1.  **Header:** Contains the brand logo, main navigation links, and a primary "Start Free Trial" Call-to-Action (CTA).
2.  **Hero:** The main introductory area with a large headline, an elevator pitch, and a prominent "Join the Movement" CTA.
3.  **Feature Highlights:** A **CSS Grid** section showcasing three key benefits: Custom Workouts, Nutrition Planning, and Live Coaching.
4.  **Testimonials:** A section dedicated to social proof, featuring two customer success stories using a flexible **Flexbox** arrangement.
5.  **Footer:** Contains copyright information and utility links (Privacy Policy, Terms of Service).
