# Ecom · Django product catalog

A learning project that combines Django templates with a Django REST Framework API. It covers product browsing, account management and serialization of product data.

## Code tour

- [Models](eapp/models.py) define products, categories and profiles.
- [Views](eapp/views.py) handle account actions and product requests.
- [Serializers](eapp/serializers.py) define the API representation of a product.

## Explore locally

```bash
git clone https://github.com/AnasNihal/ecom.git
cd ecom
python -m venv .venv
source .venv/bin/activate
```

Install the project dependencies in the new environment and configure a local database before running the following commands. A reproducible dependency manifest is still needed.

```bash
python manage.py check
python manage.py migrate
python manage.py runserver
```
