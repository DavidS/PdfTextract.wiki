For my case, every character come out from ExtractText method was broken.
However, every character has consistent rule that every byte value of ASCII character was 29 less than I expected.
So I add 29 to all byte from char and convert to char again then completely done well.
I attach my modified method which was located last of the cs file with CString parameter.
Value 29 might be varied. Try everything and never give up fellows.

`private static void ExtractText(CString obj, StringBuilder target)
        {
            //target.Append(obj.Value);
            byte[] bytes = Encoding.UTF8.GetBytes(obj.Value.ToCharArray());
            for (int i = 0; i <= bytes.Count() - 1; i++)
            {
                if (!bytes[i].Equals(new byte()))
                {
                    bytes[i] += 29;
                }
            }
            char[] chrs = Encoding.UTF8.GetChars(bytes);
            foreach (char chr in chrs)
            {
                if (!chr.Equals(new char()))
                {
                    target.Append(chr);
                }
            }
        }
`

Even this PdfTextract, I think almost 10 times faster than iText. Thanks to all PdfSharp and PdfTextract supporters.
I hope this helps people who suffered with 'c# pdf extract text free' subject. lol.