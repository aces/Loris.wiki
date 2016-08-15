---

_**under construction**_

---

As of LORIS **17.0** (future release late 2016), Loris Form will replace [[HTML QuickForm|https://pear.php.net/package/HTML_QuickForm]] 

Loris Form permits only specific element types (_to be confirmed_):  
* dropdown select
* multiselect 
* textbox (brief text answers)
* text area
* numerical
* date
* label
* score columns (static for calculated values, not for data entry)

### Note on Radio buttons and Checkboxes
Radio buttons and checkboxes are not allowed by Loris Form for a very important reason: distinguishing No from Not Answered in data entry responses is critical for statistical validity of clinical data.
* A checkbox left blank doesn’t distinguish a No response from Not Answered (or Ignored)
* Each individual radio button is treated by PHP as a separate form element and so would require a separate database field for every valid response to a single question.  For binary (yes/no) questions, a select-dropdown (options: yes/no/NotAnswered) is still preferable anyway, in order to distinguish No from Not Answered.
