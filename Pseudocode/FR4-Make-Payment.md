START

    DISPLAY "Total Payment Amount"

    INPUT payment_method

    PROCESS payment

    IF payment is SUCCESSFUL THEN

        UPDATE Order Status TO "Paid"

        DISPLAY "Payment Successful"

    ELSE

        DISPLAY "Payment Failed"

    END IF

END