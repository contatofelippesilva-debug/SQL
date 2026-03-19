# SQL
SELECT 
    split_part(Deal_title, ' - ', 1) AS Lead_Name,
    split_part(Deal_title, ' - ', 2) AS Construtora
FROM FACT_DEALS;
