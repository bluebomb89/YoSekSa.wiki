for Oracle :  WHERE user_id LIKE ’%’ || #{userId} || ’%’
for MySql :   WHERE user_id LIKE  CONCAT(’%’, #{userId}, ’%’)