void gpu_print_text(Buffer buffer, uint8_t ox, uint8_t oy, uint8_t foreground, uint8_t background, const char *text)
print null-terminated char array with given foreground and background color to position (ox, oy) on given buffer

void gpu_print_transparent_text(Buffer buffer, uint8_t ox, uint8_t oy, uint8_t foreground, const char *text)
print null-terminated char array with given foreground color to position (ox, oy) on given buffer

void gpu_swap_buf(void)
swap front- and backbuffer

void gpu_send_buf(Buffer buffer, uint8_t ox, uint8_t oy, uint8_t sx, uint8_t sy, const uint8_t *buffer)
send data from buffer of given width sx and height xy to position (ox, oy) on given buffer

void gpu_display_buf(Buffer buffer, uint8_t ox, uint8_t oy, uint8_t sx, uint8_t sy, const uint8_t *buffer)
call gpu_send_buf() and gpu_swap_buf()

void gpu_send_alpha_buf(Buffer buffer, uint8_t ox, uint8_t oy, uint8_t sx, uint8_t sy, uint8_t alpha, const uint8_t *buffer)
gpu_send_buf() but pixels of color <alpha> are excluded from rendering

void gpu_blank(Buffer buffer, uint8_t blank_with)
Set every bit in the video buffer to <blank_with>, subsequently only color 0 or color 7 are possible

void gpu_reset(void)
GPU will reset

void gpu_update_palette(const uint16_t *palette)
set data at <palette> as new palette, where every color equals one uint16_t as gpio port configuration

void gpu_request_drm (void)
change rendering mode to direct rendering mode (DRM)

void gpu_block_frame (void)
wait for next rising edge of gpu_ready

void gpu_block_frames(uint32_t frames)
call gpu_wait_for_ready() <frames> times

void gpu_block_ack(void)
wait until last gpu operation is concluded