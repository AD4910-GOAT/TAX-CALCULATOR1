from breezypythongui import EasyFrame
 
 
class TaxCodeDemo(EasyFrame):
 
    """Application window for the tax calculator."""
 
    def __init__(self):
        """Sets up the window and the widgets."""
        EasyFrame.__init__(self, title = "Tax Calculator")
 
        # Label and field for the income
        self.addLabel(text = "Enter your Annual Income",
                      row = 0, column = 0)
        self.incomeField = self.addFloatField(value = 0.0,
                                              row = 0,
                                              column = 1)
       
        # Label and field for the exemption amount
        self.addLabel(text = "Enter Age",
                      row = 1, column = 0)
        self.exeField = self.addFloatField(value = 0.0,
                                           row = 1,
                                           column = 1)
       
         # Label and field for the number of dependents
        self.addLabel(text = "Enter value 1 for calculating old tax slab and value 2 for calculating new tax slab ",
                      row = 2, column = 0)
        self.depField = self.addIntegerField(value = 0,
                                             row = 2,
                                             column = 1)
 
        # The command button
        self.addButton(text = "Compute", row = 3, column = 0,
                       columnspan = 2, command = self.computeTax)
 
        # Label and field for the tax
        self.addLabel(text = "Total tax",
                      row = 4, column = 0)
        self.taxField = self.addFloatField(value = 0.0,
                                           row = 4,
                                           column = 1,
                                           precision = 2)
 
    # The event handler method for the button
    def computeTax(self):
        """Obtains the data from the input fields and uses
        them to compute the tax, which is sent to the
        output field."""
        income = self.incomeField.getNumber()
        numDependents = self.depField.getNumber()
        exemptionAmount = self.exeField.getNumber()
        a1=income
        a2=0
        a3=0
        tax=0
        #tax = (income - numDependents * exemptionAmount) * .15
        if exemptionAmount <= 59:        
           
            if numDependents == 1:
                if a1 > 0 and a1 <= 250000:
                    tax = 0
                elif a1 >= 250000 and a1 <= 500000:
                    a2 = (0.05 * (a1 - 250000))
                    a3 = ((a2 * 0.04) + a2)
                    tax = a3
                elif a1 >= 500000 and a1 <= 750000:
                    a2 = (12500 + (0.1 * (a1 - 250000)))
                    a3 = ((a2 * 0.04) + a2)
                    tax = a3
                elif a1 >= 750000 and a1 <= 1000000:
                    a2 = (25000 + (0.15 * (a1 - 250000)))
                    a3 = ((a2 * 0.04) + a2)
                    tax = a3
                elif a1 >= 1000000 and a1<= 1250000:
                    a2 = (37500 + (0.2 * (a1 - 250000)))
                    a3 = ((a2 * 0.04) + a2)
                    tax = a3
                elif 1 >= 1250000 and a1 <= 1500000:
                    a2 = (50000 + +(0.25 * (a1 - 25000)))
                    a3 = ((a2 * 0.04) + a2)
                    tax = a3
                else:
                    if a1 >= 1500000:
                        a2 = (62500 + (0.3 * (a1 - 25000)))
                        a3 = ((a2 * 0.04) + a2)
                        tax = a3
            else:    
                if numDependents == 2:
                    if a1 <= 250000:  
                        tax = 0
                    elif a1 <= 500000:
                        tax = (a1 - 250000) * 0.05
                    elif a1 <= 750000:
                        tax = (a1 - 500000) * 0.10 + 12500
                    elif a1 <= 1000000:
                        tax = (a1 - 750000) * 0.15 + 37500
                    elif a1 <= 1250000:  
                        tax = (a1 - 1000000) * 0.20 + 75000
                    elif a1 <= 1500000:
                        tax = (a1 - 1250000) * 0.25 + 125000
                    else:
                        tax = (a1 - 1500000) * 0.30 + 187500
                       
        elif exemptionAmount>= 60 and exemptionAmount <= 79:
            if numDependents == 1 or numDependents == 2:
                if a1 <= 300000:
                    tax = 0
                elif a1 <= 500000:
                    tax = (a1 - 300000) * 0.05
                elif a1 <= 1000000:
                    tax = (a1 - 500000) * 0.20 + 10000
                else:
                    tax = (a1 - 1000000) * 0.30 + 110000
   
        elif exemptionAmount >= 80:
            if numDependents == 1 or numDependents == 2:
                if a1 <= 500000:
                    tax = 0
                elif a1 <= 1000000:
                    tax = (a1 - 500000) * 0.20
                else:
                    tax = (a1 - 1000000) * 0.30 + 1000000  
       
       
        #tax=a3
        self.taxField.setNumber(tax)
 
#Instantiate and pop up the window.
TaxCodeDemo().mainloop()


