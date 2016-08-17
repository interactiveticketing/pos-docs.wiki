Command Line to convert pdfs to png
-----------------------------------

    ls *.pdf | xargs -I '{}' sips -s format png '{}' --out '{}'.png