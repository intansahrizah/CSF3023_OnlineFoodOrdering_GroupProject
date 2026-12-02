START
  INPUT selected_food, quantity
  ADD selected_food to Cart
  DISPLAY Order Summary (Total Price)
  
  DISPLAY "Confirm Order? (Yes/No)"
  INPUT confirm
  
  IF confirm == "Yes" THEN
    SAVE Order to Database
    DISPLAY "Order Placed Successfully"
  ELSE
    DISPLAY "Order Cancelled"
  END IF
END