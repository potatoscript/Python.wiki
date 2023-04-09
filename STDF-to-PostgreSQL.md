- Upload.py
```python
import os
from psycopg2 import Error, connect
importt pandas as pd
import subprocess
from VarData import connection, uploadFileDirectory, dataTable, masterTable, engine, tdfdumptool

# run the stdfdump.jar to create csv file from stdf
os.chdir(uploadFileDirectory)
for f in os.listdir():
   file_name = os.path.basename(f)
   base_name, extension = os.path.splitext(file_name)
   if extension == '.std':
      cmd = ["java", "-jar", stdfdumptool, f]
      process = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE)
      stdout, stderr = process.communicate()
      os.remove(f)

# Handling CSV file to store its data into PostgreSQL
cur = connection.cursor()
skiprows = [1]
os.chdir(uploadFileDirectory)
for f in os.listdir()
   try:
      csv_file_name = os.path.basename(f)
      base_name, extension = os.path.splitext(csv_file_name)
      if extension != '.jar':
         if '_spec.csv' in csv_file_name:
            os.remove(f)
         elif extension == '.csv':
            df_id = pd.read_csv(f, usecols=[5, 15], skiprows=skiprows)
            df_all = pd.read_csv(f, skiprows=skiprows)
            
            # convert all the columns data of the row into a string separated by comma
            cols = df_all.columns
            df_data = df_all[cols].apply(lambda row: ','.join(row.values.astype(str)), axis=1)
            
            # change the title name for particular column 
            df_ID = pd.DataFrame({Field1:df_id['pid'], Field2:df_id['wid']})
            df_DATA = pd.DataFrame({Field3: df_data})
   
            result = pd.concat([df_ID, df_DATA], axis=1)
            result.fillna(0, inplace=True)
        
            # index=False argument tells Pandas not to write the row numbers as an extra column in the CSV file
            result.to_sql('tmp_table', engine, if_exists='replace', index=False)

            query = " CREATE TABLE IF NOT EXISTS Public.\""+dataTable+"\" AS SELECT * FROM tmp_table WITH NO DATA;"
            query += " DELETE FROM Public.\""+dataTable+"\" e WHERE EXISTS(SELECT 1 FROM tmp_table t WHERE t.\""+Field1+"\", \""+Field2+"\"
            query += ", \""+Field3+"\") SELECT * FROM tmp_table;"
            query += " DROP TABLE tmp_table;"
   
            # Create master table and insert the master value if not exist
            df = pd.read_csv(f)
            # To combine the headers of a pandas DataFrame into a single string with comma separation 
            header_str = ','.join(df.columns)

            # To read the value of a specific cell in a CSV or get the value at column 'wid' and row number 3
            wid = df.at[3, 'wid'] 

            query += "CREATE TABLE IF NOT EXISTS Public.\""+masterTable+"\"(id SERIAL PRIMARY KEY, \""+Field2+"\" varchar(20), \""+masterField+"\" varchar);
            # INSERT data based on a condition
            query += "INSERT INTO Public.\""+masterTable+"\"(\""+Field2+"\", \""+masterField+"\")"
            query += " SELECT '"+wid+"', '"+header_str+"'"
            query += " WHERE NOT EXISTS(SELECT 1 FROM Public.\""+masterTable+"\" WHERE \""+Field2+"\" = '"+wid+"');"
            
            cur.execute(query)
            connection.commit()
            if connection:
               os.remove(f)
    
     except(Exception, Error) as error:
         print("Error :", error)
         continue

     if connection:
       cur.close()
       connection.close()
```







