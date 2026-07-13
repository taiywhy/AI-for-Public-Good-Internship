This project builds off of the already made Quicker repository by someworldstoolate
https://github.com/somewordstoolate/Quicker

By asking the model a clinical question, the model will go through a series of 5 phases to give a medical recomendation to that question.
1. Question Decomp: Breaking the question down into a PICO format
2. Gathering Records: Taking that PICO format and grabbing as many as 24,000 records of that topic from PubMed
3. Filtering Records: Sift through those records generally using the abstract and title and comparing to the PICO. Filter through again but the full text with PICO
4. Evidence Assesment: Data extraction from the documents and weighs the risk of bias in the records
5. Recomendation: Takes the evidence profile and makes a recommendation

My Quicker has the same pipeline, but uses a much smaller and open source model. It also will only look for as many as 500 records rather than 24,000.

Claude was used to help make this project
Here is the link to the main chat with multiple of the phases in it:
https://claude.ai/share/977530e7-9d2b-4d11-a975-4dd63ab7ebed 
