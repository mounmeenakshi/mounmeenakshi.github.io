---
# An instance of the About widget.
# Documentation: https://wowchemy.com/docs/page-builder/
widget: about

# Activate this widget? true/false
active: true

# This file represents a page section.
headless: true

# Order that this section appears on the page.
weight: 20

title: 

# [design.spacing]
# Customize the section spacing. Order is top, right, bottom, left.
css_style: "padding-top: 20px; padding-bottom: 20px;"

# design:
#   background:
#       gradient_start: '#4bb4e3'
#       gradient_end: '#2b94c3'
#       gradient_angle: 180


# Choose the user profile to display
# This should be the username (folder name) of a profile in your `content/authors/` folder.
# See https://wowchemy.com/docs/get-started/#introduce-yourself
author: admin

design:
  # Set to true to show the profile photo next to the intro text.
  show_photo: false
  spacing:
    padding: ["40px", "0", "40px", "0"]
  background:
    image: jet_streamlines_background.jpg
    image_size: cover
    image_position: center
    # Images shown one after another behind the intro (files in assets/media/).
    # The first one should be the same as `image` above.
    slides:
      - jet_streamlines_background.jpg
      - jet_velocity_background.jpg
      - outflow_background.jpg
      - synchrotron_background.jpg
      - jet_background.jpg
      - jet_oiii_background.jpg
      - jet_vel_disp_background.jpg
    slide_seconds: 5
    text_color_light: true
---
