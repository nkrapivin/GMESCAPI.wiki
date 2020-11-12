# Welcome to the GMESCAPI wiki!

Read this first, please https://github.com/nkrapivin/GMESCAPI/wiki/Generic-Docs

Here I'll explain how to use the GMESCAPI extension.

Let's suppose you've already imported the extension into your project and made an object.

## Basic Usage

First, make variables for width and height, busy flag, device index, and the async id:
```
width = 320;
height = 240;
busy = false;
device = 0;
async_id = -1;
```
Then, since GameMaker doesn't let us write into the Video RAM, the only reliable way to transfer pictures is through buffers.

I made a helper function `gm_escapi_offset` that can calculate the buffer size needed to store n-many frames, or if you have a buffer with multiple frames, you can use this function to get the position of the n-th frame.

You use it like so:
```
buf = buffer_create(gm_escapi_offset(width, height, 1), buffer_fixed, 4);
```

The last argument is how many frames you want to store, we only want one.

The buffer will be fixed, and aligned by four bytes, since each pixel is encoded by four bytes.

Oh, also make a variable for the surface:
```
surf = -1;
```

It's not recommended to make surfaces in the Create event, we'll do it in the draw event

Then in some keypress event do this:
```
if (busy) exit;
busy = true;
async_id = gm_escapi_capture_async(device, width, height, buf, 0);
```

The last argument is the offset, but since our buffer only has space for one frame, we set it to zero.

This will initiate the capturing in a separate thread, and the function will return the async id, keep in mind that you ***cannot*** initiate two asynchronous events for a single camera, one event - one camera. Otherwise the game may hang or crash.

The result of the capture operation will be sent in the Async - Social event (as Social is the event that YoYo tells you to use in DLLs):
```
var ev_type = async_load[? "event_type"];
switch (ev_type)
{
    case "escapi_capture_result":
    {
        var my_id = async_load[? "escapi_async_id"];
        if (my_id != async_id) exit;

        busy = false;
    }
    default: break;
}
```

Here we check if the event came from GMESCAPI, and that it corresponds to our `async_id`, if all of this is true, we simply set the `busy` flag to false, although you may put some custom logic here.

Now, we can finally draw the surface... in the Draw event:
```
if (busy) exit;
if (!surface_exists(surf)) surf = surface_create(width, height);

buffer_set_surface(buf, surf, 0, 0, 0);
draw_surface(surf, x, y);
```

Here, if we're not busy capturing the frame, we create the surface if it doesn't exist, then we copy the pixels from the buffer to the surface, and draw the surf.

Now you may notice that the code works, but the image is blurry, this is because when you ask the camera to capture a photo, it's not ready to make a capture right away, it has to focus.

You can use the `gm_escapi_set_focus_frames` function to set the amount of frames the camera should make into the same buffer.

Put this code after all the stuff in the Create event:
```
gm_escapi_set_focus_frames(10); // adjust this please.
```

It means that the camera will make 10 pictures, instead of one, and return the 10th to you. This should let the camera focus properly. Sometimes 10 is not enough, make it adjustable.

## Advanced Usage & Camera Properties

# TODO!