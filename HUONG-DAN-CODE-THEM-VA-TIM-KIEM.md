# Hướng dẫn giải thích code thêm bài và tìm kiếm AJAX

Tài liệu dành cho bản mã nguồn trong thư mục `ltw` chứa tệp này. Đường dẫn bên dưới tính từ thư mục đó. Số dòng tham chiếu theo mã nguồn ngày 17/12/2026; nếu số dòng thay đổi, dùng Ctrl + F tìm tên hàm.

## 1. Mở những tệp nào khi thuyết trình?

| Tệp | Nội dung cần giải thích |
|---|---|
| [papers.php](papers.php) | Nút nộp bài, điều phối yêu cầu, form, xử lý thêm, SQL và toàn bộ tìm kiếm AJAX |
| [config.php](config.php) | Hàm tạo URL, PDO, đọc dữ liệu, kiểm tra đăng nhập, kiểm tra và lưu PDF |
| [assets/js/app.js](assets/js/app.js) | Bắt sự kiện nộp form, gửi Fetch POST, nhận JSON và chuyển trang |
| [database/schema.sql](database/schema.sql) | Cấu trúc bảng papers và các khóa liên kết |

Trong `papers.php`, các vùng `#region` có thể thu gọn trong VS Code. Có thể dùng Outline để chuyển đến hàm.

## 2. Luồng thêm bài: từ giao diện đến khi tạo thành công

```text
Giao diện danh sách: + Nộp bài mới
    → GET papers.php?action=create
    → create_paper() gọi paper_form()
    → Trình duyệt hiển thị form nhập bài
    → Người dùng nhập thông tin, chọn PDF, bấm Nộp bài nghiên cứu
    → app.js gom FormData và Fetch POST về papers.php?action=create
    → PHP kiểm tra yêu cầu, người dùng, dữ liệu, thời hạn và PDF
    → INSERT INTO papers và commit
    → PHP trả JSON chứa đường dẫn chi tiết
    → JavaScript chuyển trang
    → GET papers.php?action=detail&id=...
    → PHP đọc bài vừa lưu và hiển thị chi tiết
```

Luồng thành công có ba yêu cầu HTTP: GET mở form, POST lưu bài, GET xem chi tiết. Mỗi yêu cầu mới làm PHP chạy lại tệp nhận yêu cầu từ đầu.

### Bước 1. Nút “+ Nộp bài mới” ở đâu?

Mở `papers.php`, dòng 218–220, trong hàm `show_papers()`:

```php
<?php if ($u['role'] === 'author'): ?>
    <a class="btn btn-primary" href="<?= e(url('paper-form')) ?>">+ Nộp bài mới</a>
<?php endif; ?>
```

- Đây là thẻ liên kết được trình bày như nút bằng các class Bootstrap.
- Điều kiện `if` chỉ cho tác giả thấy nút.
- `url('paper-form')` tạo địa chỉ; `e()` mã hóa giá trị trước khi đưa vào HTML.

Trong `config.php`, hàm `url()` bắt đầu ở dòng 137. Dòng 147 định nghĩa:

```php
'paper-form' => ['papers.php', ['action' => isset($params['id']) ? 'update' : 'create']],
```

Khi không truyền `id`, hàm chọn `create`. Cuối hàm:

```php
return app_base() . $file . ($query ? '?' . http_build_query($query) : '');
```

`http_build_query()` đổi mảng `['action' => 'create']` thành chuỗi `action=create`. Ví dụ chạy bằng Apache trong thư mục ltw sẽ tạo `/ltw/papers.php?action=create`.

### Bước 2. Bấm nút thì code nào chạy?

Trình duyệt gửi GET đến `papers.php?action=create`. Trong `papers.php`, dòng 2, 5 và 6:

```php
require __DIR__ . '/config.php';
```

```php
$action = is_string($_GET['action'] ?? null) ? $_GET['action'] : 'list';
$method = $_SERVER['REQUEST_METHOD'];
```

`require` nạp cấu hình và các hàm dùng chung. Ở yêu cầu này, `$action` nhận `create`, `$method` nhận `GET`.

PHP kiểm tra action và phương thức hợp lệ, lấy người đăng nhập bằng `require_user()`, lấy thông tin hội thảo bằng `conference()`. Sau đó dòng 28 chọn:

```php
case 'create': create_paper($u, $c, $method); break;
```

Đây là lệnh gọi hàm xử lý thêm bài. `$u` là người dùng, `$c` là thông tin hội thảo, `$method` là phương thức yêu cầu.

### Bước 3. Hàm nào cho hiện form?

Trong `papers.php`, dòng 333–336:

```php
function create_paper(array $u, array $c, string $method): void {
    // Bước 3: Chỉ tác giả được nộp; author_id luôn lấy từ tài khoản đăng nhập.
    require_user(['author']);
    if ($method === 'GET') { paper_form($u, $c); return; }
```

Đây là phần đầu của hàm; phần còn lại xử lý lưu bài. PHP kiểm tra vai trò Author. Với GET, nó gọi `paper_form()` rồi `return`, nên chưa chạy đoạn INSERT thêm bài.

`paper_form()` được định nghĩa trong chính `papers.php`, dòng 417:

```php
function paper_form(array $u, array $c, ?array $p = null): void {
    paper_header($u, $c, 'paper-form');
?>
```

`paper_header()` ở dòng 95 nạp `includes/header.php` để xuất đầu trang và menu. HTML tiếp theo trong `paper_form()` xuất form. Cuối hàm nạp footer. Khi thêm mới, `$p` mặc định là `null`; khi sửa, `$p` chứa bài hiện có.

### Bước 4. Form nào hiện ra, nhập xong bấm ở đâu?

Trong `papers.php`, dòng 438:

```php
<form class="row g-4 ajax-form" method="post" enctype="multipart/form-data"
      action="<?= e(url($p ? 'api/papers/update' : 'api/papers/create')) ?>">
```

Form dùng chung cho thêm và sửa. Vì thêm mới có `$p = null`, action chọn `api/papers/create`; hàm `url()` chuyển tên này thành `papers.php?action=create`.

| Thành phần | Ý nghĩa |
|---|---|
| `class="ajax-form"` | Dấu hiệu để app.js gắn sự kiện submit |
| `method="post"` | Dữ liệu nộp bài gửi bằng POST |
| `enctype="multipart/form-data"` | Cho phép gửi cả trường chữ và tệp PDF |
| `action` | Địa chỉ PHP nhận dữ liệu |
| `token_field()` bên trong form | Xuất trường ẩn chứa token CSRF |

Các tên trường phải khớp với tên PHP đọc:

| Giao diện | Thuộc tính name | PHP nhận |
|---|---|---|
| Tiêu đề | title | `$_POST['title']` |
| Tóm tắt | abstract | `$_POST['abstract']` |
| Từ khóa | keywords | `$_POST['keywords']` |
| Đồng tác giả | coauthors_text | `$_POST['coauthors_text']` |
| Chọn PDF | pdf | `$_FILES['pdf']` |

Nhập xong, bấm **Nộp bài nghiên cứu ↗** ở dòng 484–486. Nút button nằm trong form, không ghi type nên mặc định là submit. Khi thêm mới, biểu thức `$p ? 'Lưu thay đổi' : 'Nộp bài nghiên cứu'` chọn nhãn nộp bài. Nếu cổng nhận bài đóng thì nút bị disabled.

### Bước 5. Cái gì thu dữ liệu và gửi lên PHP?

Mở `assets/js/app.js`, dòng 66–69:

```javascript
document.querySelectorAll('.ajax-form').forEach(form => {
  form.addEventListener('submit', async event => {
    // Giữ nguyên trang để gửi form bằng fetch thay cho submit mặc định.
    event.preventDefault();
```

Đây là phần đầu của bộ xử lý sự kiện. JavaScript tìm các form có class ajax-form và lắng nghe submit. `event.preventDefault()` ngăn trình duyệt gửi form theo cách mặc định, để JavaScript gửi bằng Fetch. Mã tiếp theo tạm khóa nút và xóa thông báo cũ.

Lệnh gửi ở dòng 78, trình bày xuống dòng cho dễ đọc:

```javascript
const response = await fetch(form.action, {
  method: 'POST',
  body: new FormData(form),
  headers: {'X-CSRF-Token': csrf},
  credentials: 'same-origin'
});
```

- `new FormData(form)` gom các trường có name và tệp đã chọn.
- `fetch()` gửi yêu cầu đến form.action, tức địa chỉ thêm bài.
- `method: 'POST'` xác định cách gửi; dữ liệu form nằm trong phần thân yêu cầu.
- Token CSRF được gửi trong header để PHP kiểm tra. Cookie phiên đăng nhập được gửi cùng yêu cầu.
- `await` tạm dừng phần tiếp theo của hàm async này trong lúc chờ phản hồi, không đóng băng toàn bộ trình duyệt.

### Bước 6. PHP nhận POST và đọc dữ liệu

`papers.php` chạy lại từ đầu. Lúc này `$action = 'create'`, `$method = 'POST'`.

Lưu ý: `action=create` nằm trong URL nên vẫn đọc bằng `$_GET['action']`, dù yêu cầu dùng phương thức POST. Các trường form được nhận trong `$_POST`, tệp nhận trong `$_FILES`.

Trước switch, dòng 23–25 kiểm tra:

```php
if ($method === 'POST') check_csrf();
$u = require_user();
$c = conference();
```

Switch lại gọi `create_paper()`. Hàm kiểm tra Author, bỏ qua nhánh GET và chạy phần đọc dữ liệu ở dòng 338:

```php
$title = text_input('title', 10, 255);
$abstract = text_input('abstract', 50, 10000);
$keywords = text_input('keywords', 2, 255);
$coauthors = text_input('coauthors_text', 0, 1000);
```

`text_input()` trong `config.php`, dòng 167, đọc `$_POST[$key]`, kiểm tra chuỗi, trim khoảng trắng đầu/cuối và kiểm tra độ dài. Ví dụ tiêu đề cần 10–255 ký tự. Các kiểm tra ở PHP vẫn cần thiết vì người dùng có thể gửi yêu cầu mà không qua form.

### Bước 7. Kiểm tra thời hạn, lưu PDF và INSERT

Trong `create_paper()`, dòng 343–349:

```php
db()->beginTransaction();
try {
    // Bước 5: Kiểm tra lại cổng nhận bài tại thời điểm lưu.
    $c = conference(true);
    if (!submissions_open($c)) fail(409, 'Hiện không nhận bài.');
    // Bước 6: Kiểm tra PDF (đuôi, MIME, chữ ký, dung lượng), đổi tên và lưu tệp.
    $file = receive_pdf(true);
```

Đây là phần đầu của khối try. Transaction cho phép hoàn tác các thay đổi SQL nếu việc lưu thất bại. `conference(true)` đọc và khóa bản ghi cấu hình trong transaction để kiểm tra thời gian nhận bài tại lúc lưu.

`receive_pdf(true)` trong `config.php`, dòng 331, bắt buộc có PDF. Hàm đọc `$_FILES['pdf']`, kiểm tra lỗi upload, nguồn tệp, dung lượng tối đa 10 MiB, đuôi pdf, MIME application/pdf và chữ ký `%PDF-`. Tệp hợp lệ được đổi tên ngẫu nhiên và lưu bằng `move_uploaded_file()`.

Sau đó, dòng 351–359 ghi database:

```php
query(
    'INSERT INTO papers (author_id, title, abstract, keywords, coauthors_text,
        pdf_storage_key, pdf_original_name, pdf_size, pdf_mime)
     VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)',
    [$u['id'], $title, $abstract, $keywords, $coauthors,
        $file['key'], $file['name'], $file['size'], $file['mime']]
);
$id = (int) db()->lastInsertId();
db()->commit();
```

Các dấu ? nhận lần lượt giá trị trong mảng bên dưới. `author_id` lấy từ tài khoản đăng nhập `$u['id']`, không lấy từ trường tác giả do người dùng gửi lên. Trạng thái bài mới dùng mặc định submitted của bảng papers.

Hàm `query()` trong `config.php`, dòng 120:

```php
function query(string $sql, array $params = []): PDOStatement {
    $statement = db()->prepare($sql);
    $statement->execute($params);
    return $statement;
}
```

`prepare()` chuẩn bị câu SQL, `execute()` thực thi với tham số. `lastInsertId()` lấy mã bài vừa tạo; `commit()` xác nhận các thay đổi SQL.

Database lưu thông tin bài và metadata PDF, còn nội dung PDF nằm trong kho tệp. Nếu có lỗi trước khi commit, catch gọi rollback và dọn PDF vừa lưu. Transaction SQL không tự hoàn tác tệp nên phải dọn tệp bằng code riêng.

### Bước 8. Nhận kết quả và mở trang chi tiết

Cuối `create_paper()`, dòng 367:

```php
paper_saved($u, $id);
```

Hàm `paper_saved()` ở dòng 101 gọi `json_response()` trả JSON có success, message và data.redirect. Ví dụ mã bài mới là 15:

```json
{
  "success": true,
  "message": "Đã lưu thay đổi.",
  "data": {
    "redirect": "/ltw/papers.php?action=detail&id=15"
  }
}
```

`json_response()` dùng json_encode() để xuất JSON và exit để kết thúc yêu cầu PHP. Khi đó JavaScript đọc phản hồi ở app.js, dòng 80–82:

```javascript
const result = await response.json();
if (!response.ok || !result.success) throw new Error(result.message || 'Không thể xử lý yêu cầu.');
if (result.data?.redirect) { window.location.assign(result.data.redirect); return; }
```

**response.json() không gọi create_paper().** Yêu cầu từ fetch() đã khiến PHP chạy create_paper(); response.json() chỉ đọc nội dung phản hồi và chuyển JSON thành dữ liệu JavaScript.

`window.location.assign()` mở đường dẫn chi tiết bằng một yêu cầu GET mới. Nhánh detail gọi `show_paper()` ở dòng 519; hàm `paper()` SELECT và kiểm tra quyền xem trước khi xuất giao diện bài vừa tạo.

Nếu POST gặp lỗi, PHP trả JSON báo lỗi; app.js hiện thông báo trong form. Khối finally mở lại nút sau khi yêu cầu kết thúc.

## 3. Luồng tìm kiếm AJAX

Toàn bộ phần tìm kiếm chính nằm trong vùng 2 của `papers.php`, từ dòng 113 đến 330. JavaScript tìm kiếm nằm ngay trong tệp này.

```text
Nhập từ khóa q, chọn status
    → Bấm Tìm kiếm hoặc Enter
    → JavaScript gom bộ lọc và Fetch GET format=html
    → papers.php chọn action=list
    → show_papers() gọi list_papers()
    → WHERE giới hạn quyền + từ khóa + trạng thái
    → SELECT COUNT(*) và SELECT danh sách
    → paper_results() xuất HTML kết quả
    → JavaScript đọc response.text()
    → Thay nội dung vùng papers-result
```

Tìm kiếm chỉ đọc dữ liệu bằng SELECT, không INSERT hay UPDATE. Không tìm theo từng phím gõ; thay trạng thái rồi bấm Tìm kiếm để áp dụng bộ lọc.

### Bước 1. Form tìm kiếm và nút nằm ở đâu?

Trong `papers.php`, dòng 258–290, form có id paper-filters. Các dòng đầu:

```php
<form
    id="paper-filters"
    class="filter-bar"
    action="<?= e(url($paperListRoute ?? 'dashboard')) ?>"
    data-api-url="<?= e(url('papers', ['action' => 'list', 'format' => 'html'])) ?>"
>
```

- Ô tìm kiếm có `name="q"`, nhận tối đa 100 ký tự.
- Select trạng thái có `name="status"`.
- Nút ở dòng 289: `<button class="btn btn-outline-light">Tìm kiếm</button>`.
- data-api-url là thuộc tính dữ liệu để JavaScript lấy địa chỉ AJAX: `papers.php?action=list&format=html`.
- Vùng nhận kết quả có `id="papers-result"`, dòng 291.

Form không ghi method nên mặc định GET. Khi JavaScript bị tắt, form vẫn gửi GET theo action và PHP dựng lại toàn trang. Khi mở danh sách lần đầu, kết quả đã được PHP dựng sẵn bằng `paper_results($data)`.

### Bước 2. JavaScript thu bộ lọc và gửi GET

Trong `papers.php`, dòng 302–305:

```javascript
const searchForm = document.querySelector('#paper-filters');
const searchResult = document.querySelector('#papers-result');
searchForm.addEventListener('submit', async event => {
    event.preventDefault(); // Giữ nguyên trang, chỉ thay vùng kết quả.
```

Đây là phần đầu của sự kiện submit. Code tiếp theo tạm khóa nút để tránh gửi trùng. Trong khối try, dòng 312–314:

```javascript
const params = new URLSearchParams(new FormData(searchForm));
params.set('page', '1');
const response = await fetch(searchForm.dataset.apiUrl + '&' + params);
```

`FormData` lấy q và status; `URLSearchParams` chuyển chúng thành chuỗi tham số URL. Tìm mới luôn quay về trang 1. Fetch không ghi method nên mặc định là GET.

Ví dụ tìm IoT, chọn trạng thái đã nộp:

```text
papers.php?action=list&format=html&q=IoT&status=submitted&page=1
```

Các giá trị nằm trong URL nên PHP đọc bằng `$_GET`. `dataset.apiUrl` là cách JavaScript truy cập thuộc tính HTML data-api-url.

### Bước 3. PHP chọn nhánh danh sách

Trong phần điều phối, `$action = 'list'`, `$method = 'GET'`, `$format = 'html'`. Sau khi kiểm tra đăng nhập, dòng 27 gọi:

```php
case 'list': show_papers($u, $c, $format); break;
```

Trong hàm `show_papers()`, dòng 204–207:

```php
function show_papers(array $u, array $c, string $format): void {
    $data = list_papers($u);
    if ($format === 'json') json_response(['success' => true, 'data' => $data]);
    if ($format === 'html') { paper_results($data); return; }
```

Đây là phần đầu hàm. `list_papers()` thực hiện truy vấn. Với format=html, PHP xuất riêng HTML kết quả rồi return, nên không xuất lại header, toàn bộ form và footer. API format=json vẫn tồn tại, nhưng nút tìm kiếm hiện tại dùng format=html.

### Bước 4. Tạo điều kiện WHERE và giới hạn quyền

Hàm `list_papers()` bắt đầu ở dòng 115:

```php
$filters ??= $_GET;
$where = []; $params = [];
if ($u['role'] === 'author') { $where[] = 'p.author_id=?'; $params[]=$u['id']; }
```

Nếu không truyền mảng bộ lọc riêng, hàm dùng `$_GET`. `$where` chứa các điều kiện SQL; `$params` chứa giá trị tương ứng với dấu ?.

- Tác giả: chỉ tìm trong bài có author_id bằng ID của mình.
- Admin: không thêm điều kiện giới hạn tác giả, được tìm toàn bộ bài.
- Reviewer: chỉ tìm bài được phân công và có trạng thái đang/đã phản biện theo điều kiện của module.

Tiếp theo, PHP kiểm tra q và status là chuỗi, trim từ khóa và giới hạn tối đa 100 ký tự. Nếu có từ khóa, dòng 132–136 tạo điều kiện:

```php
$like = '%' . strtr($search, ['!'=>'!!','%'=>'!%','_'=>'!_']) . '%';
$clause = "(p.title LIKE ? ESCAPE '!' OR p.keywords LIKE ? ESCAPE '!'";
array_push($params,$like,$like);
if ($u['role'] === 'admin') { $clause .= " OR u.full_name LIKE ? ESCAPE '!'"; $params[]=$like; }
$where[] = $clause . ')';
```

Với từ khóa IoT, mẫu tìm kiếm là `%IoT%`, nghĩa là tìm chuỗi có chứa IoT. Các ký tự %, _ và ! do người dùng nhập được escape để tìm như văn bản thường. Admin được tìm thêm tên tác giả. Nội dung người dùng được truyền qua tham số, không ghép trực tiếp vào câu SQL.

Nếu chọn trạng thái, PHP kiểm tra trạng thái thuộc danh sách cho phép rồi thêm:

```php
$where[]='p.status=?'; $params[]=$status;
```

Ví dụ với một tác giả tìm IoT, chọn submitted, điều kiện tương đương:

```sql
WHERE p.author_id = ?
  AND (p.title LIKE ? ESCAPE '!' OR p.keywords LIKE ? ESCAPE '!')
  AND p.status = ?
```

Các tham số theo thứ tự: ID tác giả, `%IoT%`, `%IoT%`, `submitted`.

### Bước 5. SELECT từ database

Trong `list_papers()`, dòng 149–160:

```php
$sql = ' FROM papers p JOIN users u ON u.id=p.author_id' . ($where ? ' WHERE ' . implode(' AND ',$where) : '');
$total = (int)query('SELECT COUNT(*)' . $sql,$params)->fetchColumn();
$pages = max(1,(int)ceil($total/10));
$page = min($pages,max(1,(int)($filters['page'] ?? 1))); $offset=($page-1)*10;
$items = query(
    'SELECT p.id,p.title,p.keywords,p.status,p.submitted_at,'
    . 'u.full_name AS author_name'
    . $sql
    . " ORDER BY p.submitted_at DESC,p.id DESC LIMIT 10 OFFSET $offset",
    $params
)->fetchAll();
```

- JOIN users lấy tên tác giả từ bảng users.
- COUNT(*) đếm tổng kết quả theo cùng điều kiện quyền và bộ lọc.
- Mỗi trang tối đa 10 bài; OFFSET xác định bỏ qua bao nhiêu bài ở các trang trước.
- ORDER BY ưu tiên bài nộp mới nhất; ID giúp thứ tự ổn định khi trùng thời gian.
- fetchAll() lấy các dòng kết quả thành mảng PHP.

Hàm bổ sung nhãn trạng thái, ngày hiển thị, URL chi tiết rồi trả mảng gồm items, total, page và pages.

### Bước 6. PHP dựng HTML kết quả

`show_papers()` truyền mảng vừa nhận vào `paper_results()`, được định nghĩa ở dòng 170. Hàm này duyệt items bằng foreach và xuất từng thẻ bài báo, ví dụ:

```php
<h3 class="paper-card-title"><?= e($item['title']) ?></h3>
```

`e()` mã hóa nội dung trước khi đưa vào HTML. Nhờ đó tiêu đề chứa ký tự HTML vẫn hiển thị như nội dung, không trở thành mã thực thi. Nếu không có bài phù hợp thì xuất “Chưa có kết quả”.

### Bước 7. JavaScript nhận HTML và thay danh sách

Quay lại JavaScript trong `papers.php`, dòng 315–318:

```javascript
const html = await response.text();
if (!response.ok) throw new Error(html);
// Bước 7: Nhận HTML đã được PHP mã hóa và thay riêng danh sách bài báo.
searchResult.innerHTML = html;
```

`response.text()` đọc phản hồi HTML thành chuỗi. `innerHTML` thay nội dung bên trong papers-result; không tải lại toàn trang. Nội dung người dùng trong HTML đã được PHP mã hóa bằng e().

Nếu lỗi mạng hoặc PHP trả lỗi, catch dùng textContent hiện thông báo. Cuối cùng, finally mở lại nút và bỏ trạng thái aria-busy.

Phân trang hiện tại dùng liên kết GET thông thường, giữ q và status, nên chuyển trang sẽ tải lại trang. Chỉ thao tác bấm Tìm kiếm hoặc Enter dùng Fetch thay riêng vùng kết quả. JavaScript hiện không cập nhật thanh địa chỉ sau tìm kiếm AJAX.

Thẻ script dùng nonce từ `script_nonce()` để phù hợp với Content Security Policy của ứng dụng. Nonce cho phép đúng đoạn script được máy chủ xuất chạy, không phải tham số tìm kiếm hay dữ liệu gửi vào SQL.

## 4. Những điểm dễ nhầm khi giải thích

| Câu hỏi | Trả lời |
|---|---|
| response.json() chạy thì create_paper() mới chạy? | Không. Fetch gửi yêu cầu khiến PHP gọi create_paper(). response.json() chỉ đọc JSON phản hồi. |
| JavaScript ghi trực tiếp vào database? | Không. JavaScript gửi HTTP; PHP dùng PDO thực thi SQL. |
| GET để hiện form và POST lưu bài có chạy liên tục trong một lần PHP? | Không. Đây là hai yêu cầu, PHP chạy lại tệp từ đầu ở mỗi yêu cầu. |
| Có POST thì $_GET không còn dùng được? | Vẫn dùng được cho tham số nằm trong URL, như action=create. |
| require có chạy hết mọi hàm được định nghĩa trong config.php? | Không. Nó chạy mã ngoài hàm và nạp định nghĩa hàm; thân hàm chỉ chạy khi được gọi. |
| Thêm và tìm kiếm cùng nhận JSON? | Thêm nhận JSON; tìm kiếm hiện tại nhận HTML bằng response.text(). |
| PDF có nằm trong database? | Nội dung PDF ở kho tệp. Database lưu tên, khóa lưu trữ, dung lượng và MIME. |
| Tìm kiếm có thay đổi bài không? | Không. Tìm kiếm dùng SELECT. Thêm bài dùng INSERT. |

## 5. Thứ tự mở code khi thuyết trình

### Thêm bài

1. papers.php dòng 219: chỉ nút + Nộp bài mới.
2. config.php dòng 147: giải thích đường dẫn action=create.
3. papers.php dòng 28, rồi 333: điều phối và nhánh GET gọi form.
4. papers.php dòng 417, 438 và 484: form, nơi nhận dữ liệu và nút nộp.
5. app.js dòng 66 và 78: sự kiện submit, FormData và Fetch POST.
6. papers.php dòng 23, 28, rồi 338: kiểm tra yêu cầu và đọc dữ liệu POST.
7. papers.php dòng 343–359: kiểm tra thời hạn, lưu PDF, INSERT và commit.
8. config.php dòng 120: prepare/execute thực thi SQL; schema.sql: cột và khóa của bảng papers.
9. papers.php dòng 367, app.js dòng 80–82: trả JSON, chuyển trang chi tiết.

Câu trình bày mẫu: “Tác giả mở form bằng GET. Khi nộp, JavaScript gom dữ liệu và PDF gửi POST. PHP kiểm tra quyền, thời hạn và dữ liệu, lưu PDF rồi INSERT vào bảng papers bằng PDO. Lưu thành công thì PHP trả JSON để trình duyệt mở bài vừa tạo.”

### Tìm kiếm

1. papers.php dòng 258–292: ô q, trạng thái, nút và vùng kết quả.
2. papers.php dòng 302–314: bắt submit, gom bộ lọc và Fetch GET.
3. papers.php dòng 27, 204: chọn danh sách và gọi hàm truy vấn.
4. papers.php dòng 115–160: giới hạn quyền, WHERE, COUNT và SELECT.
5. papers.php dòng 170: dựng HTML kết quả và mã hóa nội dung.
6. papers.php dòng 315–318: nhận HTML, thay vùng danh sách.

Câu trình bày mẫu: “Người dùng nhập từ khóa và chọn trạng thái rồi bấm Tìm kiếm. JavaScript gửi bộ lọc bằng GET. PHP giới hạn dữ liệu theo vai trò và dùng SELECT có tham số để tìm bài. PHP trả HTML kết quả, JavaScript thay riêng danh sách nên không cần tải lại toàn trang.”
