# Chirpy




# From the Chirpy project root

# Load DB_URL from .env for this terminal
source .env

# Apply pending database migrations
goose -dir sql/schema postgres "$DB_URL" up

# Regenerate Go database code after changing sql/queries/*.sql
sqlc generate

# Start the server
go run .


# See whether migrations are pending/applied
source .env
goose -dir sql/schema postgres "$DB_URL" status

# Confirm DB_URL was loaded
echo "$DB_URL"
