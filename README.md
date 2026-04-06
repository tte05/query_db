# query_db
Which staff members made the highest revenue for each store and deserve a bonus for the year 2017?

#1 method with Max Rank
WITH staff_revenue AS (
    SELECT
        s.store_id,
        s.staff_id,
        s.first_name,
        s.last_name,
        SUM(p.amount) AS total_revenue
    FROM staff s
    JOIN payment p
        ON p.staff_id = s.staff_id
    WHERE p.payment_date >= DATE '2017-01-01'
      AND p.payment_date <  DATE '2018-01-01'
    GROUP BY
        s.store_id,
        s.staff_id,
        s.first_name,
        s.last_name
),
store_max_revenue AS (
    SELECT
        store_id,
        MAX(total_revenue) AS max_revenue
    FROM staff_revenue
    GROUP BY store_id
)
SELECT
    sr.store_id,
    sr.staff_id,
    sr.first_name,
    sr.last_name,
    sr.total_revenue
FROM staff_revenue sr
JOIN store_max_revenue smr
    ON sr.store_id = smr.store_id
   AND sr.total_revenue = smr.max_revenue
ORDER BY sr.store_id, sr.staff_id;

#2 with dense method 
WITH staff_revenue AS (
    SELECT
        s.store_id,
        s.staff_id,
        s.first_name,
        s.last_name,
        SUM(p.amount) AS total_revenue
    FROM staff s
    JOIN payment p
        ON p.staff_id = s.staff_id
    WHERE EXTRACT(YEAR FROM p.payment_date) = 2017
    GROUP BY
        s.store_id,
        s.staff_id,
        s.first_name,
        s.last_name
),
ranked_staff AS (
    SELECT
        store_id,
        staff_id,
        first_name,
        last_name,
        total_revenue,
        DENSE_RANK() OVER (
            PARTITION BY store_id
            ORDER BY total_revenue DESC
        ) AS revenue_rank
    FROM staff_revenue
)
SELECT
    store_id,
    staff_id,
    first_name,
    last_name,
    total_revenue
FROM ranked_staff
WHERE revenue_rank = 1
ORDER BY store_id, staff_id;
