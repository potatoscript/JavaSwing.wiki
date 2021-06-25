- We create an instance of our code example and make it visible on the screen.<br>
  The `invokelater()` method places the application on the Swing Event Queue.<br>
  It is used to ensure that all UI updates are concurrency safe.<br>
  In other words, it is to prevent GUI from hanging in certain situations.
- Class name = JdbcExample
```java
  public static void main(String[] args){
     EventQueue.invokeLater(()->{
        JdbcExample ex = new JdbcExample();
        ex.setVisible(true);
     });
  }
```