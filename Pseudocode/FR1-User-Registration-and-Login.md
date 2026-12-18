START

    DISPLAY "1. Register"
    DISPLAY "2. Login"

    INPUT choice

    IF choice == 1 THEN

        INPUT name
        INPUT email
        INPUT password

        SAVE user details TO Database

        DISPLAY "Registration Successful"

    ELSE IF choice == 2 THEN

        INPUT email
        INPUT password

        CHECK user in Database

        IF user exists AND password is correct THEN
            DISPLAY "Login Successful"
        ELSE
            DISPLAY "Login Failed"
        END IF

    END IF

END