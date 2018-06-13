All IWSA classes which output pairwise form distances share a tab-separated output format. The first seven columns of this format are identical across programs:

1. The **concept ID** as used in the CLDF file for the two words being compared.
2. The **language ID of the first form** as specified in the CLDF file (typically an ISO 639-3 code).
3. The **language ID of the second form** as specified in the CLDF file (typically an ISO 639-3 code).
4. The **orthographic representation of the first form**, value of the Word_Form column in the CLDF file.
5. The **orthographic representation of the second form**, value of the Word_Form column in the CLDF file.
6. The **IPA representation of the first form**, re-tokenized from the IPA column in the CLDF file.
7. The **IPA representation of the second form**, re-tokenized from the IPA column in the CLDF file.

The remaining columns contain various distance values for the two word forms, and depend on the program you are running. For explanation, check the documentation of the respective executable class.