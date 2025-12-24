/* QUERY 1: JOIN \\*
SELECT
    b.id          AS booking_id,
    u.name        AS customer_name,
    v.vehicle_name,
    b.start_date,
    b.end_date
FROM bookings b
INNER JOIN users u     ON b.user_id = u.id
INNER JOIN vehicles v  ON b.vehicle_id = v.id;


/* QUERY 2: NOT EXISTS \\*
SELECT v.*
FROM vehicles v
WHERE NOT EXISTS (
    SELECT 1
    FROM bookings b
    WHERE b.vehicle_id = v.id
);


/* QUERY 3: WHERE \\*
SELECT v.*
FROM vehicles v
WHERE v.type = 'car'
  AND v.availability_status = 'available';


//* QUERY 4: GROUP BY + HAVING \\*
SELECT
    v.id           AS vehicle_id,
    v.vehicle_name,
    COUNT(b.id)    AS total_bookings
FROM vehicles v
INNER JOIN bookings b ON b.vehicle_id = v.id
GROUP BY v.id, v.vehicle_name
HAVING COUNT(b.id) > 2;
