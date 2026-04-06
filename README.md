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

Which five movies were rented more than the others, and what is the expected age of the audience for these movies?
#1 через COUNT + ORDER BY
SELECT
    f.title,
    f.rating,
    COUNT(r.rental_id) AS rental_count
FROM rental r
         JOIN inventory i ON r.inventory_id = i.inventory_id
         JOIN film f ON i.film_id = f.film_id
GROUP BY f.film_id, f.title, f.rating
ORDER BY rental_count DESC
LIMIT 5;

#2 через DENSE_RANK
WITH film_rentals AS (
    SELECT
        f.film_id,
        f.title,
        f.rating,
        COUNT(r.rental_id) AS rental_count
    FROM rental r
             JOIN inventory i ON r.inventory_id = i.inventory_id
             JOIN film f ON i.film_id = f.film_id
    GROUP BY f.film_id, f.title, f.rating
),
     ranked_films AS (
         SELECT
             title,
             rating,
             rental_count,
             (ROW_NUMBER)DENSE_RANK() OVER (ORDER BY rental_count DESC) AS rank
         FROM film_rentals
     )
SELECT
    title,
    rating,
    rental_count
FROM ranked_films
WHERE rank <= 5
ORDER BY rental_count DESC;

Which actors/actresses didn't act for a longer period of time than the others?
#1 через DENSE_RANK()
WITH actor_last_film AS (
    SELECT
        a.actor_id,
        a.first_name,
        a.last_name,
        MAX(f.release_year) AS last_release_year
    FROM actor a
             JOIN film_actor fa ON a.actor_id = fa.actor_id
             JOIN film f ON fa.film_id = f.film_id
    GROUP BY a.actor_id, a.first_name, a.last_name
),
     ranked_actors AS (
         SELECT
             actor_id,
             first_name,
             last_name,
             last_release_year,
             DENSE_RANK() OVER (ORDER BY last_release_year ASC) AS rn
         FROM actor_last_film
     )
SELECT
    actor_id,
    first_name,
    last_name,
    last_release_year
FROM ranked_actors
WHERE rn = 1
ORDER BY actor_id;

#2 через MIN() от максимального года
WITH actor_last_film AS (
    SELECT
        a.actor_id,
        a.first_name,
        a.last_name,
        MAX(f.release_year) AS last_release_year
    FROM actor a
             JOIN film_actor fa ON a.actor_id = fa.actor_id
             JOIN film f ON fa.film_id = f.film_id
    GROUP BY a.actor_id, a.first_name, a.last_name
)
SELECT
    actor_id,
    first_name,
    last_name,
    last_release_year
FROM actor_last_film
WHERE last_release_year = (
    SELECT MIN(last_release_year)
    FROM actor_last_film
)
ORDER BY actor_id;

