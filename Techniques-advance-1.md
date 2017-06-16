# [Rails Advance 1]
## 1. Nested Attribute (fields_for, reject_if, allow_destroy, ...)
### cho phép lưu thuộc tính của bản ghi này thông qua bản ghi khác
	`class Lesson < ActiveRecord::Base`
		`has_many :results`
		`accepts_nested_attributes_for :results, allow_destroy: true, reject_if: proc { |attributes| attributes[:answer_id].blank? }`
	`end`
### Có thể truyền thuộc tính của results vao lesson
	`def member_params`
           `params.require(:lesson).permit :name, results_attributes:`
      `[:id, :answer_id]`
        `end`

# 2. Batch Update

# 3. Form_for
	# phương thức tạo ra một form cho phép người dùng có thể create hoặc update các thuộc tính của một model object cụ thể
	# https://viblo.asia/DuyTran/posts/924lJXBXKPM#
	form_for @user do |f|
		f.text_field :first_name,  id: "abc", class: "abc"
		f.email_field :email
		f.password_field :password
		f.submit "Create my account", class: "btn btn-primary"

# 4. Call back function
# 5. Macro (generate, rake, spring, ...)
# 6. Ajax (Rails ajax, jQuery ajax)
# 7. Seed
# 8. RESTful (http://www.infoq.com/articles/rest-introduction) 
# 9. Association (has_many/has_one/belongs_to)
# 10. Transaction
# 11. Resources, Nested Resources
	# Resources tao index action
	# Nested Resources

	class Magazine < ApplicationRecord	#model.rb
	  has_many :ads
	end
	 
	class Ad < ApplicationRecord	#model.rb
	  belongs_to :magazine
	end

	resources :magazines do 	#routes.rb
	  resources :ads
	end

# 12. Resource
	# Resource khong tao index acion
	resources: Index, new, create, show, edit, update, destroy
	resource: 				new, create, show, edit, update, destroy

# 13. Export CSV, Excel
# 14. Rake task
# 15. CSRF Protection
# 16. Coffee
# 17. Concerns

# 18. Scope
class Post < ActiveRecord::Base
	scope :by_status, -> status {where status: status }
	scope :recent, -> {order "posts.updated_at DESC"}
	  # thực hiện truy vấn mỗi lần gọi scope
	end
  # Có thể gọi liên tiếp: 
  Post.by_status(params[:status]).recent
  # SELECT "posts".* FROM "posts" WHERE "posts"."status" = 'published'
	#   ORDER BY posts.updated_at DESC

	# Khác với class method khi input là nil hoặc blank

	# Scope với những truy vấn yêu cầu logic không quá phức tạp hoặc cần sự kết nối nhiều truy vấn với nhau. 
	# Class method sẽ dành cho những công việc yêu cầu độ khó logic nhiều hơn, yêu cầu nhiều tham số đầu vào hơn.
	
	# Mở rộng scope
	scope :page, -> num {  } do
		def per num
		end

		def first_page?
		end

		def last_page?
		end
	end

# 19. I18n (mutil language, dictionary, time format, number format, ...)
# 20. Search form, filter form
# 21. Gem Config (https://github.com/railsconfig/config)
# 22. Eager Loading Associations
# 23. Validation
	VALID_EMAIL_REGEX = /\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i
  validate :email, presence: true, length: {maximum: 255},
           format: {with: VALID_EMAIL_REGEX},
           uniqueness: true #ko cho phép tồn tại >1 bản ghi giống nhau
  validate :email, uniqueness: {case_sensitive: false} # khong cho phep luu EMAIL@gmail.com khi da ton tai email@gmail.com         
  add_index :email, unique: true # xu ly truong hop khi co 2 ng cung luu 2 email giong nhau cung 1 luc

# 24. Environment Variable
# 25. MVC
# 26. Module mixin
# 27. Proc / Lambda
# 28. Debug Javascipt code
# 29. Jquery selector
# 30. CSS selector
# 31. Ruby Nil Object
# ====================
# 32. Delegate
class Candidate < ActiveRecord::Base
  has_one :CandidateDetail
  delegate :artist, to: :CandidateDetail
end
class CandidateDetail < ActiveRecord::Base
  belongs_to :Candidate
end
#thông thường nếu không dùng delegate chúng ta muốn lấy ra trường artist trong model schedule thì ta sẽ phải query:
Candidate.CandidateDetail.artist
# Với delegate ta có thể lấy artist bằng cách :
Candidate.artist

# 33. New & Create
	User.create = User.new + User.save
# 34. Gem bcrypt: encoding password
	has_secure_password #model.rb
	# automatically adds an "authenticate" method to the corresponding model objects
