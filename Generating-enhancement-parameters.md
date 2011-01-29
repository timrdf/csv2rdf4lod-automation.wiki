Enhancement parameters are generated automatically when running the initial raw conversion. They appear in `manual/`.

### Implementation

    java edu.rpi.tw.data.csv.impl.CSVHeaders <file> [headerLineNumber]

Returns the values in the first row of a CSV file -- one per line. Other rows can be returned by indicating a row number.

    bash-3.2$ java edu.rpi.tw.data.csv.impl.CSVHeaders manual/FY99_Supp_CIC_R\&D_Budget_Cross_Cut.csv
    Reference:
    FY 1999 Supplement to the President's Budget
    
    
    
    
    
    
    bash-3.2$ 

The headers are actually on the fourth row of this CSV:

    bash-3.2$ java edu.rpi.tw.data.csv.impl.CSVHeaders manual/FY99_Supp_CIC_R\&D_Budget_Cross_Cut.csv 4
    Agency
    
    High End Computing and Computation
    Large Scale Networking
    
    High Confidence Systems
    Human Centered Systems
    Education, Training, & Human Resources
    TOTAL
    bash-3.2$ 

### What's next?

[[Reusing enhancement parameters for multiple versions or datasets]]