START

    FETCH food list FROM Database

    DISPLAY "Food List"

    FOR EACH food IN food list DO
        DISPLAY food name
        DISPLAY price
        DISPLAY availability
    END FOR

END