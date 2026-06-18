BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

Nội dung Prompt sau khi tối ưu.
Hãy viết lớp VNPayPaymentService bằng Java để thực hiện thanh toán trực tuyến qua VNPay. Yêu cầu bảo mật:

Tuyệt đối không hardcode API Key, Secret Key hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
Sử dụng biến môi trường để lấy khóa bí mật thông qua hàm System.getenv().
Tên biến môi trường sử dụng là VNPAY_HASH_SECRET.
Nếu biến môi trường không tồn tại hoặc rỗng thì phải ném ra IllegalStateException với thông báo rõ ràng.
Viết mã nguồn theo hướng dễ bảo trì, có chú thích ngắn gọn.
Trả về mã nguồn Java hoàn chỉnh trong một lớp VNPayPaymentService.

Đoạn mã nguồn Java hoàn chỉnh, an toàn do AI sinh ra


import java.util.Objects;

public class VNPayPaymentService {

private static final String ENV_HASH_SECRET = "VNPAY_HASH_SECRET";
private final String hashSecret;

public VNPayPaymentService() {
    this.hashSecret = loadHashSecret();
}

/**
 * Đọc Secret Key từ biến môi trường.
 * Không hardcode thông tin nhạy cảm trong mã nguồn.
 */
private String loadHashSecret() {
    String secret = System.getenv(ENV_HASH_SECRET);

    if (secret == null || secret.trim().isEmpty()) {
        throw new IllegalStateException(
            "Environment variable '" + ENV_HASH_SECRET + "' is missing or empty."
        );
    }

    return secret;
}

/**
 * Tạo URL thanh toán VNPay (ví dụ minh họa).
 */
public String createPaymentUrl(String orderId, long amount) {
    Objects.requireNonNull(orderId, "Order ID must not be null");

    return "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html"
            + "?orderId=" + orderId
            + "&amount=" + amount;
}

/**
 * Trả về Secret Key đã được nạp từ Environment Variable.
 */
public String getHashSecret() {
    return hashSecret;
}

public static void main(String[] args) {
    try {
        VNPayPaymentService paymentService = new VNPayPaymentService();

        String paymentUrl =
                paymentService.createPaymentUrl("ORDER001", 100000);

        System.out.println("Payment URL: " + paymentUrl);

    } catch (IllegalStateException e) {
        System.err.println("Configuration Error: " + e.getMessage());
    }
}
}