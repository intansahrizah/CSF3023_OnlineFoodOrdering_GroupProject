START

    INPUT selected_food
    INPUT quantity

    ADD selected_food TO Cart

    DISPLAY "Order Summary"
    DISPLAY "Total Price"

    DISPLAY "Confirm Order? (Yes/No)"
    INPUT confirm

    IF confirm == "Yes" THEN

        SAVE Order TO Database

        DISPLAY "Order Placed Successfully"

    ELSE

        DISPLAY "Order Cancelled"

    END IF

END