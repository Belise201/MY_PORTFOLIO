# How to Add Your Profile Picture

## Steps to Add Your Profile Picture:

1. **Prepare Your Image:**

   - Use a high-quality professional photo
   - Recommended size: 400x400 pixels or larger
   - Format: JPG, PNG, or WebP
   - Make sure you have a clear, professional-looking photo

2. **Add the Image to Your Project:**

   - Copy your profile picture file
   - Rename it to `profile-picture.jpg`
   - Place it in the `public` folder of your portfolio project
   - The file path should be: `public/profile-picture.jpg`

3. **Alternative Image Formats:**
   If your image is in a different format, you can:

   - Rename it to `profile-picture.png` or `profile-picture.webp`
   - Update the image source in `src/components/Hero.jsx` line 125:
     ```jsx
     src = "/profile-picture.png"; // or .webp
     ```

4. **Image Optimization Tips:**

   - Use a square image for best results
   - Ensure good lighting in the photo
   - Wear professional attire
   - Maintain a friendly, approachable expression
   - Consider using a neutral background

5. **Testing:**
   - After adding the image, refresh your portfolio
   - The image should appear in the hero section on the right side
   - If the image doesn't load, a fallback placeholder will be shown

## Fallback Behavior:

- If no image is found, the portfolio will show a professional placeholder
- The placeholder includes your initials and a professional icon
- This ensures your portfolio always looks polished

## Current Status:

✅ Profile picture integration is ready
✅ Fallback system is in place
✅ Responsive design supports all screen sizes
✅ Dark theme support included

Just add your `profile-picture.jpg` file to the `public` folder and you're all set!
