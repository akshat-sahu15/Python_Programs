from PyPDF2 import PdfMerger

def merge_pdfs():
    merger = PdfMerger()

    # Append the two PDF files
    merger.append(r"C:\Users\LENOVO\OneDrive\Desktop\pdf1.pdf")
    merger.append(r"C:\Users\LENOVO\OneDrive\Desktop\pdf2.pdf")

    # Write to the output file
    merger.write(r"C:\Users\LENOVO\OneDrive\Desktop\mergedpdf.pdf")
    merger.close()

    print("PDFs merged successfully !!")


# Call the function
merge_pdfs()
