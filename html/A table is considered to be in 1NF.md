A table is considered to be in 1NF if all the fields contain only scalar values(as opposed to list of values)

Example(Not 1NF)

**ISBN		Title	AuName 	   AuPhone       PubName   	PubPhone    	Price**

0-321-32132-1  Ballon   Sleepy,   321-321-1111,  Small House    714-000-0000    $34.00

&nbsp;			Snoopy,   232-234-1234 

&nbsp;			Grumpy    665-235-6532









# 1NF-Decomposition

1.place all items that appear in the repeating group in the repeating group in a  new table

2.Designate  a primary key for each new table produced

3.Duplicated in the new table the primary key of the table from which the repeating group was extracted or vice versa.  

