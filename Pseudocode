START
  DISPLAY "1. Register, 2. Login"
  INPUT choice
  
  IF choice == 1 THEN
    INPUT name, email, password
    SAVE user details to Database
    DISPLAY "Registration Successful"
    
  ELSE IF choice == 2 THEN
    INPUT email, password
    CHECK user in Database
    IF user exists AND password is correct THEN
      DISPLAY "Login Successful"
    ELSE
      DISPLAY "Login Failed"
    END IF
  END IF
END