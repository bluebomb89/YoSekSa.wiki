@Insert("INSERT INTO mvcBoard (no,name,subject,content,pwd) VALUES (#{no},#{name},#{subject},#{content},#{pwd})")
	@SelectKey(statement="SELECT NVL(MAX(no)+1,1) as no FROM mvcBoard", keyProperty="no", before=true, resultType=int.class)
	public void boardInsert(@Param("no") int no,@Param("name") String name,@Param("subject") String subject,@Param("content") String content,@Param("pwd") String pwd);