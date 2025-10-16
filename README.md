# pixel-manipulation-for-image-encryption
from PIL import Image

def process_image(input_path, output_path, key, mode='encrypt'):
    """
    Encrypts or decrypts an image using a simple XOR cipher on pixel values.

    Args:
        input_path (str): Path to the input image.
        output_path (str): Path to save the processed image.
        key (int): The integer key for the XOR operation.
        mode (str): 'encrypt' or 'decrypt'. (They are the same operation for XOR).
    """
    try:
        # 1. Open the image
        img = Image.open(input_path)
        
        # Ensure the key is an integer
        key = int(key)
        
        # 2. Get pixel data
        width, height = img.size
        # The 'getdata()' method returns a sequence of pixel values
        pixel_data = list(img.getdata())
        
        new_pixel_data = []
        
        # 3. Iterate and apply XOR
        for pixel in pixel_data:
            # Assumes an RGB image (3 channels)
            if len(pixel) >= 3:
                r, g, b = pixel[:3] # Handle potential alpha channel (A) if present
                
                # Apply the XOR operation to each color channel
                r_new = r ^ key
                g_new = g ^ key
                b_new = b ^ key
                
                # Create the new pixel tuple.
                if len(pixel) == 4: # If it had an Alpha channel, keep it
                    new_pixel = (r_new, g_new, b_new, pixel[3])
                else:
                    new_pixel = (r_new, g_new, b_new)
                    
                new_pixel_data.append(new_pixel)

        # 4. Create the new image
        new_img = Image.new(img.mode, (width, height))
        new_img.putdata(new_pixel_data)
        
        # 5. Save the result
        new_img.save(output_path)
        print(f"Successfully {mode}ed image and saved to: {output_path}")

    except FileNotFoundError:
        print(f"Error: Input file not found at {input_path}")
    except ValueError:
        print("Error: The key must be an integer.")
    except Exception as e:
        print(f"An unexpected error occurred: {e}")

# --- Example Usage ---
if __name__ == '__main__':
    
    # 1. ENCRYPTION
    print("--- Starting Encryption ---")
    input_file = "original_image.jpg"  # <-- REPLACE with your image file name
    encrypted_file = "encrypted_image.png"
    secret_key = 123  # The key must be the same for encryption and decryption!

    # Create a dummy image for testing if you don't have one
    # If you get a FileNotFoundError, you must place an image named 'original_image.jpg' 
    # in the same directory as this script, or change the file name above.
    try:
        Image.new('RGB', (100, 100), color = 'red').save(input_file)
        print(f"Created a dummy image: {input_file}")
    except:
        pass


    process_image(input_file, encrypted_file, secret_key, mode='encrypt')

    print("\n--- Starting Decryption ---")
    decrypted_file = "decrypted_image.jpg"
    
    # 2. DECRYPTION (Using the exact same key and operation)
    process_image(encrypted_file, decrypted_file, secret_key, mode='decrypt')
