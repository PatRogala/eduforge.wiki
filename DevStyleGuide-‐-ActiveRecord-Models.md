Here’s an example of a well-structured User model:

```rb
class User < ActiveRecord::Base
  # Default scope (if any)
  default_scope { where(active: true) }

  # Constants
  COLORS = %w(red green blue)

  # Attribute-related macros
  attr_accessor :formatted_date_of_birth

  # Associations
  belongs_to :country

  # Validations
  validates :email, presence: true

  # Callbacks
  before_save :cook

  # Other macros (e.g., Devise)
end
```

Key Points:
- **Default Scope**: Defines a default query condition (e.g., only active users).
- **Constants**: Store fixed values like colors or statuses.
- **Attributes**: Use `attr_accessor` for virtual attributes not stored in the database.
- **Associations**: Define relationships between models (e.g., a user belongs to a country).
- **Validations**: Ensure data integrity by validating fields (e.g., email must be present).
- **Callbacks**: Trigger actions at specific points in the lifecycle of a record (e.g., before saving).