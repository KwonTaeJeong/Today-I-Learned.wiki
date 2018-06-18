0000-00-00 00:00:00.000 형식으로 DB에 값을 넣을때에는

CONVERT(CHAR(19), GETDATE(), 20)으로 넣어주면 된다.

----------------------------------------------------

쿼리문에서 다른서버에 연결된 프로시저를 호출하는 방법

BEGIN
DECLARE @SAMPLE VARCHAR

SET @SAMPLE = 'TEST'

EXECUTE ('Call DDOFPG_QP.TEST(?)' , @SAMPLE) at PROJECT_INFO_TEST
END;