Let's use this page to crowdsource answers to questions related to the "Getting Started With Python" tutorial located at [https://www.kaggle.com/c/titanic/details/getting-started-with-python](https://www.kaggle.com/c/titanic/details/getting-started-with-python)

**Question:** An illustration of `data[ data[0::,9].astype(np.float) >= fare_ceiling, 9 ] = fare_ceiling - 1.0`.

> **Answer:** Change every string in the ninth column into number and compare it with the fare ceiling value, 40. Find all the rows in the ninth column that have values larger than or equal to 40, and replace it with `fare_ceiling - 1.0`. (Sorry I did not take complete notes on this question, so feel free to correct me. Thanks!)

**Question:** What does "rb" or "wb" mean?

> **Answer:** "r" is "read", and "w" is "write". 

**Question:** An example of reading file on Mac.

> **Answer:** `csv_file_object = csv.reader(open('/Users/Username/Documents/Kaggle/Titanic/train.csv', 'rb'))`   Note: To type a capital letter in Python on Mac, use shift, when caps lock does not work.

**Question:** How do I install and run Python on Windows?

> **Answer:** Download the Anaconda Python 2.7 distribution from [http://continuum.io/downloads](http://continuum.io/downloads) and install it. Then run the newly installed application called Spyder. Spyder is user-interface for Python that looks a lot like Rstudio or Matlab. It has console window where you can enter code line-by-line of code and see output. Even better, you can paste multiple lines of codes in the editor window and run all lines of codes by pressing F5 (or the green play button).

**Question:** How do I get Python to read the train.csv file on Windows?

> **Answer:** Use a line of code like this: `test_file=open('C:\\Users\\User\\Documents\\Kaggle\\Titanic\\csv\\test.csv', 'rb')`

**Question:** What does `.astype(np.float)` do?

> **Answer:** It converts data (that may be represented as a string or an integer) into a real number.