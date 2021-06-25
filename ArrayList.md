- Storing data in tool class
```java
   class tool{
      private String sno, code, type;
      public tool(String sno, String code, String type){
        this.sno = no;
        this.code = code;
        this.type = type;
      }
      public String getsno(){
         return sno;
      }
      public String getCode(){
        return code;
     }
   }
```
- modelData.java to fetch database data
```java
   public class modelData{
      private String code;
      public modelData(String code){
         this.code = code;
      }
      public ArrayList<tool>moldList(){
         
          ArrayList<tool>moldList = new ArrayList<>(); //declare the arraylist
         
          Connection conn = null;
          String dbURL = "jdbc:postgresql://serveraddress:port/database";
          Properties parameters = new Properties();
          parameters.put("user","schema_username");
          parameters.put("password","schema_password");
          try{
            conn = DriverMeanager.getConnection(dbURL, parameters);
            if(conn != null){
                String sql = "SELECT * FROM myTable WHERE id>'0'";
                if(code.equals("abc")==false)sql += " AND code LIKE '%"+code+"%'";
                
                PreparedStatement statement = conn.prepareStatement(sql);
                ResultSet result =  statement.executeQuery();
                tool data;
                While(result.next()){
                   data = new tool(
                          result.getString("id"),
                          result.getString("code"),     
                          result.getString("type")
                   );
                   moldList.add(data);
                }
                conn.close();
            }
         }catch(SQLException ex){JOptionPane.showMessageDialog(null,ex);}

         return moldList;

      }
   }
```













