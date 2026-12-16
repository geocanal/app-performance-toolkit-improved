# بروفايل: API / Backend

## الأولويات الحقيقية

1. p95/p99 لزمن الردود، مش المتوسط بس.
2. N+1 وIndexes وSELECT على قد الحاجة، بـ Query Plans.
3. Pagination ثابت الفرز، وPayload من غير حقول خاصة.
4. Timeouts وCircuit Breaking للخارجي؛ Retry للIdempotent بس.
5. Connection Pooling بإعدادات مفهومة ومقاسة.

## ممنوعات

- كسر API Contract (حذف حقول/تغيير معاني) كإصلاح أداء صامت.
- Cache لردود خاصة بمستخدم في Shared Cache.
- رفع حدود Pool أو Parallelism من غير قياس ضغط المصدر.
