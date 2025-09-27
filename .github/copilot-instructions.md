# AI Agent Instructions for Mike Tyson's Personal Webpage

## Project Overview
This is a simple HTML/CSS project creating Mike Tyson's personal webpage with a specific layout design. The project consists of a single HTML file (`a1.html`) that includes both HTML structure and CSS styling.

## Project Structure
- `a1.html`: Contains both HTML markup and embedded CSS styles
  - HTML section defines the page structure
  - CSS section (embedded in the same file) defines the layout and styling

## Key Layout Components
1. Container (`#container`)
   - Fixed width: 950px
   - Centered layout with silver background
   - 10px padding

2. Header (`#header`)
   - Blue background
   - Full width within container
   - Height: 150px

3. Navigation Bar (`#nav_bar`)
   - Red background
   - Positioned on the left side
   - Width: 180px, Height: 300px

4. Main Content Area (`#main_content`)
   - Yellow background
   - Contains 3 purple subcontent boxes and an advertisement section
   - Width: 725px, Height: 360px

## Layout Patterns
- The layout uses inline-block positioning for the main structural elements
- Subcontent boxes are consistently styled with:
  ```css
  .subcontent {
    height: 200px;
    width: 200px;
    background-color: purple;
  }
  ```
- Margins and padding are used for spacing (10px standard)

## Development Conventions
1. CSS Reset is applied at the start
2. All dimensions are specified in pixels
3. Colors are used as layout markers:
   - Blue: Header
   - Red: Navigation
   - Yellow: Main content
   - Purple: Subcontent boxes
   - Pink: Advertisement section

## Best Practices for Modifications
- Maintain the existing layout structure and dimensions
- Preserve the CSS reset at the top of the styles
- Keep consistent spacing (10px) throughout modifications
- Use the established color scheme for visual debugging

## Future Considerations
When making updates, consider:
- Potential separation of HTML and CSS into distinct files
- Adding responsive design elements
- Implementing actual content within the layout blocks