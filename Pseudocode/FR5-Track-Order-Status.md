START

    INPUT order_id

    FETCH order_status FROM Database

    IF order is found THEN

        DISPLAY "Order Status: " + order_status
        DISPLAY "(Pending / Preparing / Ready / Completed)"

    ELSE

        DISPLAY "Order Not Found"

    END IF

END