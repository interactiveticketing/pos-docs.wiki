Command Line to convert pdfs to png
-----------------------------------

    ls *.pdf | xargs -I '{}' sips -s format png '{}' --out '{}'.png

Add Borders
-----------

    brew update
    brew upgrade
    brew install imagemagick
    mogrify -crop 840x300+790+14 *.png
    mogrify -shave 2x2 -bordercolor black -border 2 *.png


    0.1
    6.4
    5.3
    0.2
    